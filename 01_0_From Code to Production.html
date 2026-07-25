<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>From Code to Production — CI/CD, Jenkins, Docker, Kubernetes & EKS (Beginner Overview)</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Sora:wght@400;500;600;700&family=Inter:wght@400;500;600&family=JetBrains+Mono:wght@400;500&display=swap" rel="stylesheet">
<style>
  :root{
    --bg:#0E1526; --panel:#151E33; --panel2:#1B2740; --ink:#EAF0FA; --muted:#93A2BF; --line:#26324D;
    /* one colour per tool — reused wherever that tool appears */
    --cicd:#2DD4BF;      /* teal   — the practice/pipeline   */
    --jenkins:#F0664B;   /* coral  — Jenkins                 */
    --docker:#38BDF8;    /* sky    — Docker/containers       */
    --k8s:#7C87FF;       /* indigo — Kubernetes              */
    --eks:#FFB021;       /* amber  — AWS/EKS                 */
    --accent:#2DD4BF;
    --display:'Sora',system-ui,sans-serif;
    --body:'Inter',system-ui,sans-serif;
    --mono:'JetBrains Mono',ui-monospace,monospace;
  }
  *{box-sizing:border-box;margin:0;padding:0}
  html{scroll-behavior:smooth}
  body{background:
      radial-gradient(1100px 500px at 80% -10%,rgba(124,135,255,.14),transparent),
      radial-gradient(900px 500px at 0% 0%,rgba(45,212,191,.10),transparent),
      var(--bg);
    color:var(--ink);font-family:var(--body);line-height:1.65;-webkit-font-smoothing:antialiased}
  .wrap{max-width:960px;margin:0 auto;padding:0 22px}
  h1,h2,h3,.eyebrow{font-family:var(--display)}
  code,.mono{font-family:var(--mono)}

  /* ---------- hero ---------- */
  .hero{padding:66px 0 30px;text-align:center}
  .eyebrow{display:inline-block;font-size:12px;font-weight:600;letter-spacing:.16em;text-transform:uppercase;
    color:var(--accent);background:rgba(45,212,191,.12);padding:6px 13px;border-radius:999px}
  .hero h1{font-size:clamp(30px,5.2vw,52px);font-weight:700;letter-spacing:-.02em;margin:16px 0 12px;line-height:1.05}
  .hero h1 .grad{background:linear-gradient(90deg,var(--cicd),var(--docker),var(--k8s),var(--eks));
    -webkit-background-clip:text;background-clip:text;-webkit-text-fill-color:transparent}
  .hero p{max-width:660px;margin:0 auto;color:var(--muted);font-size:18px}

  /* ---------- signature: the pipeline conveyor ---------- */
  .stage{background:linear-gradient(180deg,var(--panel),var(--panel2));border:1px solid var(--line);
    border-radius:22px;padding:26px 20px 24px;margin:38px 0 6px;box-shadow:0 30px 60px -40px #000}
  .stage .t{text-align:center;font-family:var(--display);font-weight:600;font-size:14px;color:var(--muted);margin-bottom:16px}
  .shipbtn{display:block;margin:0 auto 22px;border:none;cursor:pointer;font-family:var(--display);font-weight:600;
    font-size:15px;color:#04201c;background:linear-gradient(90deg,var(--cicd),#5EEAD4);padding:11px 24px;border-radius:999px;
    box-shadow:0 10px 26px -8px rgba(45,212,191,.7);transition:transform .15s}
  .shipbtn:hover{transform:translateY(-2px)}
  .pipe{position:relative;display:flex;align-items:stretch;gap:0;overflow-x:auto;padding:6px 2px 10px}
  .st{flex:1 0 120px;min-width:120px;text-align:center;position:relative;padding:0 4px}
  .st .ico{width:46px;height:46px;margin:0 auto 8px;border-radius:12px;display:flex;align-items:center;justify-content:center;
    font-size:22px;background:var(--panel2);border:1px solid var(--line);position:relative;z-index:2}
  .st .nm{font-family:var(--display);font-size:12.5px;font-weight:600}
  .st .sub{font-size:10.5px;color:var(--muted);font-family:var(--mono);margin-top:2px}
  .st::before{content:"";position:absolute;top:23px;left:-50%;width:100%;height:3px;background:var(--line);z-index:0}
  .st:first-child::before{display:none}
  .s1 .ico{color:var(--cicd)} .s2 .ico{color:var(--jenkins)} .s3 .ico{color:var(--jenkins)}
  .s4 .ico{color:var(--docker)} .s5 .ico{color:var(--eks)} .s6 .ico{color:var(--k8s)} .s7 .ico{color:#5EEAD4}
  /* the moving package */
  .pkg{position:absolute;top:12px;left:0;font-size:22px;opacity:0;z-index:3}
  .shipping .pkg{animation:ride 3.2s ease-in-out forwards}
  @keyframes ride{
    0%{opacity:0;left:2%} 6%{opacity:1}
    16%{left:16%} 32%{left:31%} 48%{left:47%} 64%{left:62%} 80%{left:78%}
    94%{opacity:1;left:92%} 100%{opacity:0;left:96%}
  }
  .pipe .st .ico{transition:transform .25s,box-shadow .25s}
  .shipping .s1 .ico{animation:ping .4s .0s} .shipping .s2 .ico{animation:ping .4s .5s}
  .shipping .s3 .ico{animation:ping .4s 1.0s} .shipping .s4 .ico{animation:ping .4s 1.5s}
  .shipping .s5 .ico{animation:ping .4s 2.0s} .shipping .s6 .ico{animation:ping .4s 2.5s}
  .shipping .s7 .ico{animation:ping .4s 3.0s}
  @keyframes ping{0%,100%{transform:scale(1)}50%{transform:scale(1.25);box-shadow:0 0 0 6px rgba(45,212,191,.18)}}
  .cap{text-align:center;color:var(--muted);font-size:13px;margin-top:12px}

  /* ---------- sections ---------- */
  section{padding:38px 0}
  .se{font-family:var(--display);font-size:12px;font-weight:600;letter-spacing:.14em;text-transform:uppercase;color:var(--muted);margin-bottom:8px}
  h2{font-size:clamp(23px,3.4vw,31px);font-weight:700;letter-spacing:-.015em;margin-bottom:10px}
  section>.wrap>p{color:var(--muted);font-size:16.5px;max-width:740px;margin-bottom:8px}
  .lead{color:var(--ink)!important;font-size:17px!important}
  b{color:#fff}

  .analogy{border-left:4px solid var(--c,var(--accent));background:rgba(255,255,255,.04);
    padding:13px 16px;border-radius:0 12px 12px 0;margin:16px 0;font-size:15px;color:#cdd8ee}
  .analogy b{color:var(--c,var(--accent))}

  /* tool cards */
  .tool{background:linear-gradient(180deg,var(--panel),var(--panel2));border:1px solid var(--line);
    border-left:6px solid var(--c);border-radius:16px;padding:22px 24px;margin:18px 0}
  .tool h3{font-size:20px;display:flex;align-items:center;gap:12px;margin-bottom:6px}
  .tool h3 .badge{width:34px;height:34px;border-radius:9px;display:flex;align-items:center;justify-content:center;
    font-size:18px;background:color-mix(in srgb,var(--c) 20%,transparent);border:1px solid color-mix(in srgb,var(--c) 40%,transparent)}
  .tool h3 .role{margin-left:auto;font-family:var(--mono);font-size:11px;color:#04201c;background:var(--c);
    padding:4px 10px;border-radius:6px;font-weight:600}
  .tool p{color:#c4d0e6;font-size:15px;margin:8px 0}
  .tool .chips{display:flex;flex-wrap:wrap;gap:6px;margin-top:10px}
  .tool .chips span{font-size:12px;background:color-mix(in srgb,var(--c) 14%,transparent);
    color:color-mix(in srgb,var(--c) 60%,#fff);border:1px solid color-mix(in srgb,var(--c) 30%,transparent);
    padding:4px 10px;border-radius:999px;font-weight:500}
  .t-cicd{--c:var(--cicd)} .t-jenkins{--c:var(--jenkins)} .t-docker{--c:var(--docker)}
  .t-k8s{--c:var(--k8s)} .t-eks{--c:var(--eks)}

  /* generic flow diagram block */
  .diagram{background:#0B1120;border:1px solid var(--line);border-radius:14px;padding:18px 20px;margin:16px 0;
    font-family:var(--mono);font-size:12.5px;color:#b9c6e0;overflow-x:auto;white-space:pre;line-height:1.7}

  /* k8s concept mini-grid */
  .kgrid{display:grid;grid-template-columns:repeat(3,1fr);gap:12px;margin-top:16px}
  .kc{background:var(--panel);border:1px solid var(--line);border-radius:12px;padding:14px 15px}
  .kc .n{font-family:var(--mono);font-size:11px;color:var(--k8s);font-weight:600}
  .kc h4{font-family:var(--display);font-size:14.5px;margin:4px 0 3px}
  .kc p{font-size:13px;color:var(--muted)}

  /* payoff badges */
  .payoff{display:grid;grid-template-columns:repeat(2,1fr);gap:12px;margin-top:16px}
  .po{background:var(--panel);border:1px solid var(--line);border-radius:12px;padding:14px 16px}
  .po h4{font-family:var(--display);font-size:15px;display:flex;gap:8px;align-items:center}
  .po p{font-size:13.5px;color:var(--muted);margin-top:4px}

  /* who-does-what table */
  .tbl{width:100%;border-collapse:collapse;margin-top:16px;font-size:14px;background:var(--panel);border-radius:12px;overflow:hidden}
  .tbl th,.tbl td{text-align:left;padding:12px 14px;border-bottom:1px solid var(--line);vertical-align:top}
  .tbl th{font-family:var(--display);font-size:12px;letter-spacing:.05em;text-transform:uppercase;color:var(--muted);background:var(--panel2)}
  .tbl td:first-child{font-weight:600;color:#fff;white-space:nowrap}
  .tbl .dot{display:inline-block;width:9px;height:9px;border-radius:50%;margin-right:7px;vertical-align:middle}

  /* glossary */
  .gloss{background:var(--panel);border:1px solid var(--line);border-radius:14px;margin-top:14px;overflow:hidden}
  .gloss dl{display:grid;grid-template-columns:210px 1fr}
  .gloss dt{font-family:var(--mono);font-size:12.5px;font-weight:500;color:#dfe8f7;padding:11px 16px;border-top:1px solid var(--line)}
  .gloss dd{font-size:13.5px;color:var(--muted);padding:11px 16px;border-top:1px solid var(--line)}
  .gloss .r0 dt,.gloss .r0 dd{border-top:none}

  footer{padding:36px 0 60px;text-align:center;color:var(--muted);font-size:13.5px}
  footer b{color:#dfe8f7}

  @media(max-width:760px){
    .kgrid,.payoff,.gloss dl{grid-template-columns:1fr}
    .gloss dt{border-top:1px solid var(--line);padding-bottom:2px}
    .gloss dd{padding-top:2px}
  }
  @media(prefers-reduced-motion:reduce){*{animation:none!important;transition:none!important}}
</style>
</head>
<body>

<!-- ================= HERO ================= -->
<header class="hero">
  <div class="wrap">
    <span class="eyebrow">Deployment, explained from zero</span>
    <h1>How your code gets from<br>your laptop to <span class="grad">production</span>.</h1>
    <p>You wrote the code. Now four things carry it the rest of the way — automatically. Here's the big picture of <b>CI/CD</b>, <b>Jenkins</b>, <b>Docker</b>, <b>Kubernetes</b>, and <b>EKS</b>, using one idea: <b>shipping cargo</b>.</p>

    <div class="stage">
      <div class="t">The pipeline &nbsp;·&nbsp; from a code push to live in production</div>
      <button class="shipbtn" id="shipbtn">📦 Ship it — send code down the pipeline</button>
      <div class="pipe" id="pipe">
        <span class="pkg" id="pkg">📦</span>
        <div class="st s1"><div class="ico">💻</div><div class="nm">Push code</div><div class="sub">git</div></div>
        <div class="st s2"><div class="ico">🔧</div><div class="nm">Build</div><div class="sub">jenkins</div></div>
        <div class="st s3"><div class="ico">✅</div><div class="nm">Test</div><div class="sub">jenkins</div></div>
        <div class="st s4"><div class="ico">📦</div><div class="nm">Make image</div><div class="sub">docker</div></div>
        <div class="st s5"><div class="ico">🏬</div><div class="nm">Store image</div><div class="sub">ecr</div></div>
        <div class="st s6"><div class="ico">🚢</div><div class="nm">Deploy</div><div class="sub">k8s / eks</div></div>
        <div class="st s7"><div class="ico">🌐</div><div class="nm">Live</div><div class="sub">users</div></div>
      </div>
      <div class="cap">Each stage hands off to the next. If Build or Test fails, the package never leaves the factory.</div>
    </div>
  </div>
</header>

<!-- ================= THE PROBLEM ================= -->
<section>
  <div class="wrap">
    <div class="se">Why any of this exists</div>
    <h2>The problem being solved</h2>
    <p class="lead">The old way: build the app by hand, copy files onto a server, install the right versions of everything, start it, and hope. That breaks constantly — so four ideas grew up to fix it.</p>
    <div class="payoff">
      <div class="po"><h4>😵 “Works on my machine”</h4><p>The server has different versions/settings → the app misbehaves. <b>Docker</b> fixes this.</p></div>
      <div class="po"><h4>🐌 Manual = slow &amp; error-prone</h4><p>Humans copying files forget steps and deploy at 2 a.m. <b>CI/CD + Jenkins</b> automate it.</p></div>
      <div class="po"><h4>📈 One server isn't enough</h4><p>Real traffic needs many copies on many machines, kept alive. <b>Kubernetes</b> manages them.</p></div>
      <div class="po"><h4>🧠 Running that yourself is hard</h4><p>Kubernetes' “brain” is fragile to operate. <b>EKS</b> lets AWS run it for you.</p></div>
    </div>
    <div class="analogy">💡 <b>In one line:</b> together they turn “a human manually copies code to a server and hopes” into “you push code, and it's automatically built, tested, packaged, and rolled out across a fleet of machines with no downtime.”</div>
  </div>
</section>

<!-- ================= CI/CD ================= -->
<section>
  <div class="wrap">
    <div class="se">The idea</div>
    <h2>CI/CD — automate the whole path</h2>
    <p>CI/CD is <b>not a tool — it's a practice</b>: automating the path from “code written” to “code running” as a series of steps called a <b>pipeline</b>.</p>
    <div class="tool t-cicd">
      <h3><span class="badge">🔁</span> CI / CD <span class="role">the practice</span></h3>
      <p><b>CI — Continuous Integration:</b> every code change is <b>automatically built and tested</b> the moment it's merged, so bugs are caught immediately and the shared code always works.</p>
      <p><b>CD — Continuous Delivery / Deployment:</b> the tested code is <b>automatically packaged and moved toward production</b> — either waiting for a human to click “release” (Delivery) or going all the way automatically (Deployment).</p>
      <div class="chips"><span>build</span><span>test</span><span>package</span><span>deploy</span><span>fail fast → stop</span></div>
    </div>
    <div class="analogy" style="--c:var(--cicd)">🏭 <b>A factory assembly line for code.</b> Your change enters one end; each station does one job (build, test, box); if any station finds a defect the line halts and flags it; a finished, tested product comes out ready to ship.</div>
  </div>
</section>

<!-- ================= JENKINS ================= -->
<section>
  <div class="wrap">
    <div class="se">The engine</div>
    <h2>Jenkins — the tool that runs the pipeline</h2>
    <div class="tool t-jenkins">
      <h3><span class="badge">🤖</span> Jenkins <span class="role">automation server</span></h3>
      <p>CI/CD is the idea; <b>Jenkins is a program that actually runs it</b>. It watches your code repo, and when you push, it runs your pipeline stages in order — build, test, package, deploy — on machines it manages. If a stage fails, it stops and tells you; if all pass, it ships.</p>
      <p>You describe the stages in a <span class="mono">Jenkinsfile</span>. A <b>webhook</b> from Git triggers a run on every push. A dashboard shows each run green (passed) or red (failed).</p>
      <div class="chips"><span>watches Git</span><span>runs stages</span><span>Jenkinsfile</span><span>stops on failure</span><span>alt: GitHub Actions, GitLab CI</span></div>
    </div>
    <div class="analogy" style="--c:var(--jenkins)">🧑‍🏭 <b>The factory foreman.</b> If CI/CD is the assembly line, Jenkins is the foreman who starts the line when materials arrive, runs each station in order, halts everything if a defect is found, and reports what happened. It <b>prepares and ships</b> your app — it doesn't run it in production (that's Kubernetes' job).</div>
  </div>
</section>

<!-- ================= DOCKER ================= -->
<section>
  <div class="wrap">
    <div class="se">The package</div>
    <h2>Containers &amp; Docker — the portable box</h2>
    <p>You must meet containers before Kubernetes, because Kubernetes exists to manage them.</p>
    <div class="tool t-docker">
      <h3><span class="badge">📦</span> Docker / container <span class="role">packaging</span></h3>
      <p>A <b>container</b> packages your app <b>together with everything it needs to run</b> — its runtime, libraries, config — into one sealed unit that runs <b>identically everywhere</b>: your laptop, a test server, production. That kills “works on my machine.”</p>
      <p><b>Docker</b> is the popular tool for this. An <b>image</b> is the read-only blueprint (built from a <span class="mono">Dockerfile</span>); a <b>container</b> is a running instance of an image; a <b>registry</b> (Docker Hub, or AWS <b>ECR</b>) is the warehouse images are stored in.</p>
      <div class="chips"><span>image = blueprint</span><span>container = running copy</span><span>Dockerfile = recipe</span><span>registry = warehouse (ECR)</span><span>lighter than a VM</span></div>
    </div>
    <div class="analogy" style="--c:var(--docker)">🚢 <b>A shipping container.</b> Before the standardized steel box, loading a ship meant hand-packing odd cargo — slow and unreliable. The container changed everything: pack once, and the identical box moves seamlessly from truck to crane to ship anywhere. A software container is the same — pack your app once, run it the same on any machine. (That's literally where the name and Docker's whale logo come from.)</div>
  </div>
</section>

<!-- ================= KUBERNETES ================= -->
<section>
  <div class="wrap">
    <div class="se">The conductor</div>
    <h2>Kubernetes — running a fleet of containers</h2>
    <p>In production you run <b>many</b> copies of <b>many</b> apps across <b>many</b> machines. Something must place them, restart crashed ones, scale them, load-balance, and update them with no downtime. That's <b>Kubernetes</b> (a.k.a. <b>K8s</b>) — a <b>container orchestrator</b>.</p>
    <div class="tool t-k8s">
      <h3><span class="badge">🎼</span> Kubernetes <span class="role">orchestration</span></h3>
      <p><b>The core idea — you declare, it reconciles.</b> You don't run “start a container here.” You <b>declare the desired state</b>: “run 5 copies of this image, always.” Kubernetes constantly compares reality to that and <b>fixes any difference</b>. That one idea powers everything below.</p>
      <div class="kgrid">
        <div class="kc"><div class="n">CLUSTER</div><h4>the whole fleet</h4><p>All the machines K8s manages, as one.</p></div>
        <div class="kc"><div class="n">NODE</div><h4>one machine</h4><p>A worker server that runs your containers.</p></div>
        <div class="kc"><div class="n">CONTROL PLANE</div><h4>the brain</h4><p>Makes all decisions; holds the desired state.</p></div>
        <div class="kc"><div class="n">POD</div><h4>smallest unit</h4><p>A wrapper around a container; disposable.</p></div>
        <div class="kc"><div class="n">DEPLOYMENT</div><h4>your order form</h4><p>Declares the image &amp; how many replicas.</p></div>
        <div class="kc"><div class="n">SERVICE</div><h4>stable front door</h4><p>A fixed address that load-balances across pods.</p></div>
      </div>
    </div>
    <div class="payoff">
      <div class="po"><h4>❤️‍🩹 Self-healing</h4><p>A container crashes or a machine dies → K8s starts replacements to restore your declared count.</p></div>
      <div class="po"><h4>📈 Scaling</h4><p>Change “5 replicas” to “20” (or autoscale on load) → K8s spins up more copies.</p></div>
      <div class="po"><h4>🔄 Rolling updates</h4><p>New version rolls out gradually, health-checked, <b>zero downtime</b> — and can roll back.</p></div>
      <div class="po"><h4>⚖️ Load balancing</h4><p>Traffic is spread across all healthy copies automatically.</p></div>
    </div>
    <div class="analogy" style="--c:var(--k8s)">🎼 <b>An orchestra conductor.</b> You hand it the score (“sound like <i>this</i>” = the desired state). It decides which musician (machine) plays which part (container), keeps everyone in sync, brings in a substitute instantly if someone stops (self-healing), adds players when the piece needs more sound (scaling), and swaps in new sheet music mid-performance without the audience noticing (rolling update).</div>
  </div>
</section>

<!-- ================= EKS ================= -->
<section>
  <div class="wrap">
    <div class="se">Managed for you</div>
    <h2>EKS — Kubernetes, run by AWS</h2>
    <p>Kubernetes is powerful but <b>hard to run yourself</b> — especially the control plane (the brain), which must stay highly available, secure, patched, and upgraded. Get it wrong and the whole cluster goes down.</p>
    <div class="tool t-eks">
      <h3><span class="badge">🏗️</span> EKS (Elastic Kubernetes Service) <span class="role">managed k8s</span></h3>
      <p>EKS is <b>Amazon's managed Kubernetes</b>. It's the <b>same Kubernetes</b>, but AWS <b>runs and maintains the hard part (the control plane)</b> for you — highly available, patched, backed up. You just run your apps on the worker machines.</p>
      <div class="chips"><span>managed control plane</span><span>worker nodes on EC2 / Fargate</span><span>pulls from ECR</span><span>AWS load balancers</span><span>IAM permissions</span></div>
    </div>
    <div class="analogy" style="--c:var(--eks)">🏗️ <b>Renting a fully-staffed shipping yard vs building your own.</b> You <i>could</i> buy the land, build the cranes, and hire staff to run the yard (self-managed Kubernetes) — huge and risky. EKS is renting a professionally-run yard from Amazon: it works exactly the same (real Kubernetes), but the operator handles the exhausting infrastructure so you just bring your cargo.</div>
  </div>
</section>

<!-- ================= FULL PIPELINE ================= -->
<section>
  <div class="wrap">
    <div class="se">All together</div>
    <h2>The full pipeline, end to end</h2>
    <p>Watch each tool hand off to the next — this is the payoff.</p>
    <div class="diagram">1. YOU push code to Git ──(webhook)──► wakes Jenkins

2. JENKINS runs the CI/CD pipeline:
      checkout ─► BUILD ─► TEST ─► make DOCKER IMAGE ─► push image to ECR
                            │
                    (if TEST fails, STOP — bad code never ships)

3. JENKINS tells KUBERNETES (on EKS): "use the new image"

4. KUBERNETES (EKS) does a ROLLING UPDATE:
      pull new image ─► start new pods ─► health-check ─► shift traffic ─► remove old pods
                            (zero downtime · can ROLL BACK if broken)

5. New version is LIVE — many copies, load-balanced, self-healing. Users get the update.</div>
    <div class="analogy">🧩 <b>The one-story version:</b> CI/CD is the assembly-line practice; <b style="color:var(--jenkins)">Jenkins</b> is the foreman running that line — building, testing, and boxing your app into a <b style="color:var(--docker)">Docker</b> container image; Docker is the standardized box that runs the same everywhere; <b style="color:var(--k8s)">Kubernetes</b> is the conductor running a fleet of those boxes across many machines with no downtime; and <b style="color:var(--eks)">EKS</b> is Amazon running Kubernetes' fragile brain for you.</div>
  </div>
</section>

<!-- ================= WHO DOES WHAT ================= -->
<section>
  <div class="wrap">
    <div class="se">Quick map</div>
    <h2>Who does what</h2>
    <table class="tbl">
      <thead><tr><th>Piece</th><th>What it is</th><th>Its one job</th><th>Analogy</th></tr></thead>
      <tbody>
        <tr><td><span class="dot" style="background:var(--cicd)"></span>CI/CD</td><td>a practice (not a tool)</td><td>automate build → test → deploy</td><td>the assembly line</td></tr>
        <tr><td><span class="dot" style="background:var(--jenkins)"></span>Jenkins</td><td>an automation server</td><td><b>run</b> the pipeline on each push</td><td>the factory foreman</td></tr>
        <tr><td><span class="dot" style="background:var(--docker)"></span>Docker</td><td>a packaging tool</td><td>make the app run identically anywhere</td><td>the standardized shipping box</td></tr>
        <tr><td><span class="dot" style="background:var(--k8s)"></span>Kubernetes</td><td>a container orchestrator</td><td>run &amp; manage many containers</td><td>the orchestra conductor</td></tr>
        <tr><td><span class="dot" style="background:var(--eks)"></span>EKS</td><td>managed Kubernetes on AWS</td><td>run Kubernetes' brain <b>for</b> you</td><td>a rented, staffed shipping yard</td></tr>
      </tbody>
    </table>
    <div class="analogy">🧭 <b>The clean split:</b> Jenkins gets your app <b>ready and shipped</b> (build/test/package); Kubernetes <b>runs and manages</b> it in production; EKS is <b>where that Kubernetes lives</b> (on AWS); Docker is the <b>format</b> everything travels in; CI/CD is the <b>name for the whole automated flow</b>.</div>
  </div>
</section>

<!-- ================= GLOSSARY ================= -->
<section>
  <div class="wrap">
    <div class="se">Cheat sheet</div>
    <h2>Every term, in one line</h2>
    <div class="gloss"><dl>
      <div class="r0" style="display:contents"><dt>CI</dt><dd>Continuous Integration — auto build &amp; test every change as it merges.</dd></div>
      <dt>CD</dt><dd>Continuous Delivery/Deployment — auto package &amp; release tested code.</dd>
      <dt>Pipeline</dt><dd>The ordered automated stages: build → test → package → deploy.</dd>
      <dt>Jenkins</dt><dd>Automation server that runs your CI/CD pipeline on each push.</dd>
      <dt>Jenkinsfile</dt><dd>The file describing your pipeline's stages (pipeline-as-code).</dd>
      <dt>Webhook</dt><dd>Auto notification (Git → Jenkins) that triggers a pipeline run.</dd>
      <dt>Container</dt><dd>An app packaged with all it needs, running identically anywhere.</dd>
      <dt>Docker</dt><dd>The popular tool to build and run containers.</dd>
      <dt>Image</dt><dd>The read-only blueprint a container is created from.</dd>
      <dt>Dockerfile</dt><dd>The recipe used to build an image.</dd>
      <dt>Registry / ECR</dt><dd>Warehouse where images are stored &amp; pulled (AWS = ECR).</dd>
      <dt>Kubernetes (K8s)</dt><dd>System that runs &amp; manages containers across many machines.</dd>
      <dt>Cluster</dt><dd>The whole group of machines K8s manages as one.</dd>
      <dt>Node</dt><dd>A single worker machine in the cluster.</dd>
      <dt>Control plane</dt><dd>The brain of K8s; decides &amp; holds the desired state.</dd>
      <dt>Pod</dt><dd>Smallest unit K8s runs; wraps a container; disposable.</dd>
      <dt>Deployment</dt><dd>Where you declare the image &amp; how many replicas.</dd>
      <dt>Service</dt><dd>A stable address that load-balances across pods.</dd>
      <dt>Desired state</dt><dd>What you declare; K8s continuously makes reality match.</dd>
      <dt>Self-healing</dt><dd>K8s auto-replaces crashed containers / failed nodes.</dd>
      <dt>Rolling update</dt><dd>Gradually swap old pods for new — zero-downtime deploy.</dd>
      <dt>EKS</dt><dd>AWS's managed Kubernetes (AWS runs the control plane).</dd>
      <dt>Fargate</dt><dd>AWS mode where it runs the worker machines for you.</dd>
    </dl></div>
  </div>
</section>

<footer>
  <div class="wrap">
    <p style="font-size:26px">🚢</p>
    <p><b>The whole story in one line:</b> you push code → Jenkins builds, tests, and boxes it into a Docker image → the image is stored in ECR → Kubernetes (running on EKS) rolls the new version out across a fleet of machines with zero downtime → users get the update, and it heals and scales itself.</p>
    <p style="margin-top:14px;opacity:.7">A beginner's overview — dive into each tool's details next.</p>
  </div>
</footer>

<script>
  var btn=document.getElementById('shipbtn'), pipe=document.getElementById('pipe');
  if(btn&&pipe){btn.addEventListener('click',function(){
    pipe.classList.remove('shipping'); void pipe.offsetWidth; pipe.classList.add('shipping');
  });}
</script>
</body>
</html>
