Welcome to the memberShip wiki!
<html>
<body>
<!--StartFragment--><h1 data-start="165" data-end="207">#️⃣ Architecture Decision Record (ADR)</h1>
<h1 data-start="208" data-end="267"><strong data-start="210" data-end="265">Redis Distributed Lock vs. T0 Snapshot Architecture</strong></h1>
<h3 data-start="268" data-end="307"><em data-start="272" data-end="307">“표준을 버린 것이 아니라, 문제의 본질을 다시 정의했다.”</em></h3>
<p data-start="309" data-end="350">Redis는 업계 표준이다.<br data-start="324" data-end="327">
그러나 <strong data-start="331" data-end="350">표준이 항상 최적은 아니다.</strong></p>
<p data-start="352" data-end="429">이 프로젝트가 Redis를 버리고<br data-start="370" data-end="373">
**“시점(Time)을 분리하는 아키텍처(T0 Snapshot)”**를 선택한 이유는 단순하지 않다.</p>
<blockquote data-start="431" data-end="562">
<p data-start="433" data-end="493"><strong data-start="433" data-end="491">Redis라는 바퀴는 훌륭하지만,<br data-start="453" data-end="456">
우리의 도로(제약 환경)에서는 지나치게 비싸고 무거웠다.</strong></p>
<p data-start="500" data-end="562">이 문서는 Redis Lock과 Snapshot 아키텍처를<br data-start="532" data-end="535">
정량적·정성적으로 비교한 엔지니어링 리포트다.</p>
</blockquote>
<hr data-start="564" data-end="567">
<h1 data-start="569" data-end="602">-------------------------------</h1>
<h1 data-start="603" data-end="627"><strong data-start="605" data-end="627">1. Context — 문제 정의</strong></h1>
<p data-start="629" data-end="657">우리가 직면한 문제는 단순한 동시성 충돌이 아니다.</p>
<blockquote data-start="659" data-end="775">
<p data-start="661" data-end="775">**월간 정산 배치(Long Transaction)**와<br data-start="692" data-end="695">
**실시간 주문 API(Short Transaction)**가<br data-start="731" data-end="734">
<strong data-start="736" data-end="772">단일 MySQL(8.x)에서 동시에 데이터를 수정하는 구조</strong>였다.</p>
</blockquote>
<h3 data-start="777" data-end="791">🔹 데이터 스케일</h3>
<ul data-start="792" data-end="857">
<li data-start="792" data-end="811">
<p data-start="794" data-end="811">Users: <strong data-start="801" data-end="811">30,000</strong></p>
</li>
<li data-start="812" data-end="835">
<p data-start="814" data-end="835">Orders: <strong data-start="822" data-end="835">1,000,000</strong></p>
</li>
<li data-start="836" data-end="857">
<p data-start="838" data-end="857">Badges: <strong data-start="846" data-end="857">240,000</strong></p>
</li>
</ul>
<h3 data-start="859" data-end="869">🔹 트래픽</h3>
<ul data-start="870" data-end="898">
<li data-start="870" data-end="898">
<p data-start="872" data-end="898">500 Virtual Users (JMeter)</p>
</li>
</ul>
<h3 data-start="900" data-end="909">🔹 제약</h3>
<ul data-start="910" data-end="1003">
<li data-start="910" data-end="939">
<p data-start="912" data-end="939"><strong data-start="912" data-end="937">No Redis (외부 인프라 최소화)</strong></p>
</li>
<li data-start="940" data-end="970">
<p data-start="942" data-end="970"><strong data-start="942" data-end="968">2 Core / 2GB 메모리(2C2G)</strong></p>
</li>
<li data-start="971" data-end="1003">
<p data-start="973" data-end="1003">단일 RDB 내에서 정합성 + 성능 + 비용 해결 필요</p>
</li>
</ul>
<p data-start="1005" data-end="1052">즉, 락을 걸면 장애(Timeout),<br data-start="1026" data-end="1029">
락을 풀면 정합성이 깨지는 모순 구조였다.</p>
<hr data-start="1054" data-end="1057">
<h1 data-start="1059" data-end="1092">-------------------------------</h1>
<h1 data-start="1093" data-end="1159"><strong data-start="1095" data-end="1159">2. Option A — Redis Distributed Lock (The Industry Standard)</strong></h1>
<p data-start="1161" data-end="1179">Redis 락은 이렇게 동작한다.</p>
<pre class="overflow-visible!" data-start="1181" data-end="1268"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-built_in">tryLock</span></span><span>()  → Redis RTT  
DB Tx      → Long Transaction  
</span><span><span class="hljs-built_in">unlock</span></span><span>()   → Redis RTT
</span></span></code></div></div></pre>
<h3 data-start="1270" data-end="1292">Redis Lock의 구조적 특징</h3>
<ul data-start="1293" data-end="1468">
<li data-start="1293" data-end="1318">
<p data-start="1295" data-end="1318">네트워크 왕복(RTT)이 총 2회 발생</p>
</li>
<li data-start="1319" data-end="1357">
<p data-start="1321" data-end="1357">Long Transaction 환경에서는 락 점유 시간이 증가</p>
</li>
<li data-start="1358" data-end="1396">
<p data-start="1360" data-end="1396">락 경합(lock contention)이 실제 병목으로 이어짐</p>
</li>
<li data-start="1397" data-end="1430">
<p data-start="1399" data-end="1430">TTL·Watchdog로 해소해야 함 → 복잡도 증가</p>
</li>
<li data-start="1431" data-end="1468">
<p data-start="1433" data-end="1468">Redis 장애가 전체 서비스 장애로 전파될 수 있음(SPOF)</p>
</li>
</ul>
<pre class="overflow-visible!" data-start="1470" data-end="1724"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-mermaid"><span>sequenceDiagram
    participant WAS
    participant Redis
    participant DB

    WAS-&gt;&gt;Redis: tryLock()
    Redis--&gt;&gt;WAS: Lock Granted
    WAS-&gt;&gt;DB: Long Transaction
    DB--&gt;&gt;WAS: Gap/Next-Key Lock Contention 🔥
    WAS-&gt;&gt;Redis: unlock()
</span></code></div></div></pre>
<hr data-start="1726" data-end="1729">
<h1 data-start="1731" data-end="1764">-------------------------------</h1>
<h1 data-start="1765" data-end="1826"><strong data-start="1767" data-end="1824">3. Option B — T0 Snapshot Architecture (Our Solution)</strong></h1>
<h3 data-start="1827" data-end="1855"><em data-start="1831" data-end="1855">“락이 아니라, 시간의 축을 분리한다.”</em></h3>
<p data-start="1857" data-end="1930">정산(T0)은 과거 시점만 읽는다.<br data-start="1876" data-end="1879">
실시간 API는 현재 시점만 수정한다.<br data-start="1900" data-end="1903">
둘의 시점이 겹치지 않으면 충돌 자체가 사라진다.</p>
<h3 data-start="1932" data-end="1940">Flow</h3>
<ul data-start="1941" data-end="2074">
<li data-start="1941" data-end="1979">
<p data-start="1943" data-end="1979">최초 변경만 Log Table에 기록(COW Undo-Log)</p>
</li>
<li data-start="1980" data-end="2010">
<p data-start="1982" data-end="2010">정산은 항상 T0 Snapshot 기준으로 조회</p>
</li>
<li data-start="2011" data-end="2042">
<p data-start="2013" data-end="2042">실시간 API는 자유롭게 Live Table 수정</p>
</li>
<li data-start="2043" data-end="2074">
<p data-start="2045" data-end="2074">충돌 없음 (No Lock, Non-blocking)</p>
</li>
</ul>
<pre class="overflow-visible!" data-start="2076" data-end="2197"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-mermaid"><span>flowchart LR
    A[Live Table] --&gt; C[Snapshot Router]
    B[Log Table] --&gt; C
    C --&gt; D[T0 Snapshot View]
</span></code></div></div></pre>
<h3 data-start="2199" data-end="2208">핵심 철학</h3>
<blockquote data-start="2209" data-end="2265">
<p data-start="2211" data-end="2265"><strong data-start="2211" data-end="2265">“락은 충돌을 지연시킬 뿐이다.<br data-start="2230" data-end="2233">
우리는 ‘충돌이 존재하지 않는 구조’를 만들었다.”</strong></p>
</blockquote>
<hr data-start="2267" data-end="2270">
<h1 data-start="2272" data-end="2305">-------------------------------</h1>
<h1 data-start="2306" data-end="2361"><strong data-start="2308" data-end="2361">4. Performance Comparison — RTT, Throughput, Cost</strong></h1>
<h2 data-start="2363" data-end="2387">🔹 Network (RTT) Cost</h2>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
항목 | Redis Lock | T0 Snapshot
-- | -- | --
네트워크 왕복 | 2 RTT | 0 RTT
1,000,000건 처리 | 2,000,000 RTT | 0 RTT
위험 요소 | 네트워크 지연 → Pool 고갈 | 없음

</div></div>
<blockquote data-start="4411" data-end="4453">
<p data-start="4413" data-end="4453"><strong data-start="4413" data-end="4453">MySQL 내부 패턴을 그대로 애플리케이션 레벨로 끌어올린 구조.</strong></p>
</blockquote>
<pre class="overflow-visible!" data-start="4455" data-end="4760"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-mermaid"><span>flowchart LR
    subgraph InnoDB
        A[New Row] --&gt; C
        B[Undo Log&lt;br&gt;Old Row] --&gt; C{Snapshot View}
        C --&gt; D[Visible Row]
    end

    subgraph Snapshot(App)
        E[Live Table] --&gt; F[Snapshot Router]
        G[Log Table] --&gt; F
        F --&gt; H[T0 Snapshot Result]
    end
</span></code></div></div></pre>
<hr data-start="4762" data-end="4765">
<h1 data-start="4767" data-end="4833">================================================================</h1>
<h1 data-start="4834" data-end="4891">**📌 추가 섹션 2 — Long-Running Transaction의 MySQL 엔진 리스크</h1>
<p data-start="4892" data-end="4934">(Undo 폭증 / Gap Lock / Deadlock Detector)**</p>
<p data-start="4936" data-end="4993">Redis Lock은 “애플리케이션 락”이라<br data-start="4960" data-end="4963">
<strong data-start="4963" data-end="4993">MySQL 내부의 비용 폭발을 해결하지 못한다.</strong></p>
<hr data-start="4995" data-end="4998">
<h2 data-start="5000" data-end="5048">🔥 1) Undo Log 폭증 (InnoDB Tablespace Blow-up)</h2>
<p data-start="5050" data-end="5082">Long Tx가 길어질수록 Undo Log는 계속 쌓인다.</p>
<ul data-start="5084" data-end="5168">
<li data-start="5084" data-end="5116">
<p data-start="5086" data-end="5116">purge thread 속도 &lt; undo 생성 속도</p>
</li>
<li data-start="5117" data-end="5139">
<p data-start="5119" data-end="5139">Undo tablespace 증가</p>
</li>
<li data-start="5140" data-end="5155">
<p data-start="5142" data-end="5155">Disk I/O 폭증</p>
</li>
<li data-start="5156" data-end="5168">
<p data-start="5158" data-end="5168">CPU 사용량 증가</p>
</li>
</ul>
<p data-start="5170" data-end="5204">특히 <strong data-start="5173" data-end="5204">2GB 메모리 환경에서는 즉시 병목으로 이어진다.</strong></p>
<hr data-start="5206" data-end="5209">
<h2 data-start="5211" data-end="5246">🔥 2) Gap Lock / Next-Key Lock</h2>
<p data-start="5247" data-end="5299">MySQL 기본 격리 수준 <code data-start="5262" data-end="5279">REPEATABLE READ</code>는<br data-start="5280" data-end="5283">
여전히 DB 내부 락을 건다.</p>
<ul data-start="5301" data-end="5403">
<li data-start="5301" data-end="5321">
<p data-start="5303" data-end="5321">범위 스캔 → Gap Lock</p>
</li>
<li data-start="5322" data-end="5348">
<p data-start="5324" data-end="5348">인덱스 수정 → Next-Key Lock</p>
</li>
<li data-start="5349" data-end="5379">
<p data-start="5351" data-end="5379">Redis Lock이 있어도 DB 내부는 막힌다</p>
</li>
<li data-start="5380" data-end="5403">
<p data-start="5382" data-end="5403">결국 Connection Pool 고갈</p>
</li>
</ul>
<blockquote data-start="5405" data-end="5465">
<p data-start="5407" data-end="5465"><strong data-start="5407" data-end="5465">Redis Lock 위에 MySQL Lock이 또 있다.<br data-start="5440" data-end="5443">
항상 DB Lock이 더 강하다.</strong></p>
</blockquote>
<hr data-start="5467" data-end="5470">
<h2 data-start="5472" data-end="5505">🔥 3) Deadlock Detector Cost</h2>
<p data-start="5506" data-end="5576">InnoDB는 100ms마다 deadlock scan을 수행한다.<br data-start="5542" data-end="5545">
Lock 경합이 심하면 CPU spike + 지연 증가.</p>
<pre class="overflow-visible!" data-start="5578" data-end="5843"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-mermaid"><span>sequenceDiagram
    participant API as Live API
    participant DB as MySQL(InnoDB)
    participant Det as Deadlock Detector

    API-&gt;&gt;DB: UPDATE
    DB--&gt;&gt;DB: Gap Lock / Next-Key Lock
    DB-&gt;&gt;Det: Check Deadlock 🔥
    Det--&gt;&gt;API: ROLLBACK / Retry
</span></code></div></div></pre>
<hr data-start="5845" data-end="5848">
<h1 data-start="5850" data-end="5916">================================================================</h1>
<h1 data-start="5917" data-end="5983"><strong data-start="5919" data-end="5983">📌 추가 섹션 3 — MySQL Buffer Pool &amp; Flush 관점에서 Snapshot이 유리한 이유</strong></h1>
<blockquote data-start="5985" data-end="6028">
<p data-start="5987" data-end="6028"><strong data-start="5987" data-end="6028">2GB 메모리 환경에서 Snapshot은 선택이 아니라 최적이었다.</strong></p>
</blockquote>
<hr data-start="6030" data-end="6033">
<h2 data-start="6035" data-end="6094">🔥 1) Snapshot(Log Table)은 Append-Only → Buffer Pool 친화적</h2>
<ul data-start="6095" data-end="6194">
<li data-start="6095" data-end="6109">
<p data-start="6097" data-end="6109">페이지 파편화 없음</p>
</li>
<li data-start="6110" data-end="6127">
<p data-start="6112" data-end="6127">Random I/O 없음</p>
</li>
<li data-start="6128" data-end="6145">
<p data-start="6130" data-end="6145">LRU Thrash 적음</p>
</li>
<li data-start="6146" data-end="6166">
<p data-start="6148" data-end="6166">Flush List 관리 수월</p>
</li>
<li data-start="6167" data-end="6194">
<p data-start="6169" data-end="6194">Double-write Buffer 부하 감소</p>
</li>
</ul>
<hr data-start="6196" data-end="6199">
<h2 data-start="6201" data-end="6252">🔥 2) Redis Lock 기반 구조는 Buffer Pool Thrashing 유발</h2>
<p data-start="6254" data-end="6257">패턴:</p>
<ol data-start="6259" data-end="6369">
<li data-start="6259" data-end="6275">
<p data-start="6262" data-end="6275">Hot page 충돌</p>
</li>
<li data-start="6276" data-end="6295">
<p data-start="6279" data-end="6295">Deadlock 후 재시도</p>
</li>
<li data-start="6296" data-end="6311">
<p data-start="6299" data-end="6311">동일 페이지 재로드</p>
</li>
<li data-start="6312" data-end="6340">
<p data-start="6315" data-end="6340">Buffer Pool Eviction 반복</p>
</li>
<li data-start="6341" data-end="6369">
<p data-start="6344" data-end="6369">Hit Rate 급감 → Disk I/O 폭증</p>
</li>
</ol>
<p data-start="6371" data-end="6391">2GB 환경에서는 사실상 치명적이다.</p>
<hr data-start="6393" data-end="6396">
<h2 data-start="6398" data-end="6448">🔥 3) Snapshot은 트래픽을 Live / Log로 분리 → 페이지 경쟁 제거</h2>
<ul data-start="6450" data-end="6507">
<li data-start="6450" data-end="6481">
<p data-start="6452" data-end="6481">Real-time Write: Live Table</p>
</li>
<li data-start="6482" data-end="6507">
<p data-start="6484" data-end="6507">Batch Read: Log Table</p>
</li>
</ul>
<p data-start="6509" data-end="6555">즉, <strong data-start="6512" data-end="6528">Hot Page가 분산</strong>되어 Buffer Pool이 안정적으로 유지된다.</p>
<pre class="overflow-visible!" data-start="6557" data-end="6795"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-mermaid"><span>flowchart LR
    A[Redis Lock 기반] --&gt; B[UPDATE Hot Pages]
    B --&gt; C[Buffer Pool Thrash 🔥]
    C --&gt; D[Disk Read ↑]

    E[T0 Snapshot] --&gt; F[Live Writes]
    E --&gt; G[Log Reads]
    F --&gt; H[Stable Buffer Pool]
    G --&gt; H
</span></code></div></div></pre>
<hr data-start="6797" data-end="6800">
<h1 data-start="6802" data-end="6835">-------------------------------</h1>
<h1 data-start="6836" data-end="6850">🎯 <strong data-start="6841" data-end="6850">최종 결론</strong></h1>
<p data-start="6852" data-end="6949">Redis는 훌륭하다.<br data-start="6864" data-end="6867">
그러나 우리의 문제는 Redis로 해결되지 않는<br data-start="6893" data-end="6896">
<strong data-start="6896" data-end="6945">MySQL 내부 엔진 레벨의 제약 + Long Transaction의 구조적 특성</strong>이었다.</p>
<ul data-start="6951" data-end="7050">
<li data-start="6951" data-end="6962">
<p data-start="6953" data-end="6962">Undo 폭증</p>
</li>
<li data-start="6963" data-end="6975">
<p data-start="6965" data-end="6975">Gap Lock</p>
</li>
<li data-start="6976" data-end="6997">
<p data-start="6978" data-end="6997">Deadlock Detector</p>
</li>
<li data-start="6998" data-end="7023">
<p data-start="7000" data-end="7023">Buffer Pool Thrashing</p>
</li>
<li data-start="7024" data-end="7034">
<p data-start="7026" data-end="7034">RTT 비용</p>
</li>
<li data-start="7035" data-end="7050">
<p data-start="7037" data-end="7050">Redis 장애 전파</p>
</li>
</ul>
<p data-start="7052" data-end="7094">이 모든 문제는 <strong data-start="7061" data-end="7081">락(Lock)을 설계하는 방식</strong>으로는 해결할 수 없다.</p>
<p data-start="7096" data-end="7108">해결책은 단 하나였다.</p>
<blockquote data-start="7110" data-end="7228">
<p data-start="7112" data-end="7160"><strong data-start="7112" data-end="7158">“락을 설계하는 것이 아니라,<br data-start="7130" data-end="7133">
락이 필요 없는 시점을 설계하는 것.”</strong></p>
<p data-start="7167" data-end="7228">이것이 우리가 Redis를 버리고<br data-start="7185" data-end="7188">
<strong data-start="7190" data-end="7218">T0 Snapshot Architecture</strong>를 선택한 이유다.</p></blockquote><!--EndFragment-->
</body>
</html>