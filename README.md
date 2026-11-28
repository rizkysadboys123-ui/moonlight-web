<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="theme-color" content="#090909" />
  <title>moonlight.id — Canvas Generator</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=DM+Mono:wght@400;500&family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
  <script src="https://unpkg.com/lucide@latest"></script>
  <style>
    :root{--bg:#090909;--panel:#111;--panel2:#161616;--line:#262626;--muted:#858585;--text:#f5f5f5;--soft:#c7c7c7;--white:#fff;--radius:16px}
    *{box-sizing:border-box}html{scroll-behavior:smooth}body{margin:0;background:var(--bg);color:var(--text);font-family:Inter,system-ui,sans-serif;font-size:13px;line-height:1.55}
    button,input,select,textarea{font:inherit}button{cursor:pointer}a{color:inherit;text-decoration:none}
    ::selection{background:#fff;color:#000}
    .noise{position:fixed;inset:0;pointer-events:none;opacity:.025;z-index:10;background-image:url("data:image/svg+xml,%3Csvg viewBox='0 0 180 180' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='.9' numOctaves='3' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)' opacity='.5'/%3E%3C/svg%3E")}
    .topbar{height:68px;border-bottom:1px solid var(--line);display:flex;align-items:center;justify-content:space-between;padding:0 clamp(18px,5vw,72px);position:sticky;top:0;background:rgba(9,9,9,.88);backdrop-filter:blur(18px);z-index:20}
    .brand{display:flex;align-items:center;gap:10px;font-weight:800;letter-spacing:-.7px;font-size:16px}.brand-mark{width:28px;height:28px;border:1px solid #555;border-radius:9px;display:grid;place-items:center;background:#171717}
    .brand-mark i{width:15px;height:15px}.top-right{display:flex;align-items:center;gap:18px;color:var(--muted);font-size:11px}.status{display:flex;align-items:center;gap:7px}.dot{width:6px;height:6px;background:#d9d9d9;border-radius:50%;box-shadow:0 0 10px #fff}
    .layout{max-width:1380px;margin:auto;padding:0 clamp(16px,4vw,56px);display:grid;grid-template-columns:220px minmax(0,1fr);gap:42px}
    aside{padding:34px 0;position:sticky;top:68px;height:calc(100vh - 68px);align-self:start;border-right:1px solid var(--line)}
    .nav-label{font:10px 'DM Mono',monospace;color:#666;letter-spacing:1.5px;text-transform:uppercase;margin:0 0 12px 10px}
    .nav{display:grid;gap:4px;padding-right:20px}.nav button{display:flex;align-items:center;gap:11px;border:0;background:transparent;color:#999;padding:10px 12px;border-radius:9px;text-align:left;font-size:12px;transition:.2s}.nav button:hover,.nav button.active{background:#1b1b1b;color:#fff}.nav i{width:15px;height:15px}
    .side-bottom{position:absolute;bottom:24px;left:10px;color:#555;font:10px 'DM Mono',monospace;line-height:1.8}
    main{min-width:0;padding:48px 0 80px}.hero{padding:12px 0 34px;border-bottom:1px solid var(--line);margin-bottom:28px}
    .eyebrow{font:10px 'DM Mono',monospace;letter-spacing:2px;text-transform:uppercase;color:#888;display:flex;align-items:center;gap:9px}.eyebrow:before{content:"";width:22px;height:1px;background:#888}
    h1{font-size:clamp(34px,5vw,58px);line-height:1.04;letter-spacing:-2.8px;margin:18px 0 12px;font-weight:700}h1 span{color:#777}
    .hero p{color:#888;max-width:520px;font-size:12px;margin:0}.hero-meta{display:flex;gap:22px;margin-top:26px;color:#777;font:10px 'DM Mono',monospace}.hero-meta span{display:flex;gap:7px;align-items:center}.hero-meta i{width:13px;height:13px}
    .section-head{display:flex;align-items:end;justify-content:space-between;gap:16px;margin:0 0 16px}.section-head h2{font-size:14px;margin:0;font-weight:600;letter-spacing:-.3px}.section-head p{margin:4px 0 0;color:#777;font-size:11px}
    .search-wrap{position:relative;width:min(250px,45%)}.search-wrap i{position:absolute;left:11px;top:10px;width:14px;height:14px;color:#777}.search-wrap input{width:100%;padding:9px 12px 9px 34px}
    input,select,textarea{background:#0b0b0b;border:1px solid #2b2b2b;color:#eee;border-radius:9px;padding:10px 11px;outline:none;width:100%;font-size:11px;transition:border .2s}
    input:focus,select:focus,textarea:focus{border-color:#888}input::placeholder,textarea::placeholder{color:#555}
    .tool-grid{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:10px}
    .tool-card{border:1px solid var(--line);background:#101010;border-radius:13px;padding:14px;min-height:108px;text-align:left;color:#fff;transition:.22s;position:relative;overflow:hidden}
    .tool-card:hover{border-color:#666;background:#151515;transform:translateY(-2px)}.tool-card.selected{border-color:#aaa;background:#191919}
    .tool-icon{width:30px;height:30px;border:1px solid #333;border-radius:9px;display:grid;place-items:center;margin-bottom:13px;color:#ddd}.tool-icon i{width:15px;height:15px}
    .tool-card strong{font-size:11px;display:block;font-weight:600}.tool-card small{color:#777;font-size:10px;display:block;margin-top:3px}.tool-card .arrow{position:absolute;right:13px;top:14px;color:#555}.tool-card .arrow i{width:13px;height:13px}
    .workspace{display:grid;grid-template-columns:minmax(0,1fr) minmax(260px,.78fr);gap:14px;margin-top:24px;align-items:start}
    .panel{border:1px solid var(--line);background:#101010;border-radius:var(--radius);overflow:hidden}.panel-head{padding:15px 17px;border-bottom:1px solid var(--line);display:flex;justify-content:space-between;align-items:center}.panel-head h3{font-size:12px;margin:0;font-weight:600}.panel-head span{font:10px 'DM Mono',monospace;color:#777}
    .panel-body{padding:17px}.selected-info{display:flex;gap:11px;align-items:center;margin-bottom:19px}.selected-info .tool-icon{margin:0;width:34px;height:34px}.selected-info strong{font-size:12px}.selected-info small{display:block;color:#777;font-size:10px;margin-top:2px}
    .fields{display:grid;grid-template-columns:1fr 1fr;gap:12px}.field{min-width:0}.field.full{grid-column:1/-1}.field label{display:flex;justify-content:space-between;gap:8px;color:#aaa;font-size:10px;margin:0 0 6px}.field label em{font-style:normal;color:#555;font:9px 'DM Mono',monospace}
    .url-row{display:flex;gap:6px}.url-row input{min-width:0}.upload-btn{flex:0 0 auto;border:1px solid #333;background:#1a1a1a;color:#ddd;border-radius:8px;padding:0 10px;font-size:10px;display:flex;align-items:center;gap:6px}.upload-btn:hover{background:#292929}.upload-btn i{width:13px;height:13px}
    .actions{display:flex;gap:8px;margin-top:18px}.btn{border:1px solid #444;border-radius:9px;background:#f2f2f2;color:#090909;padding:10px 14px;font-size:11px;font-weight:700;display:inline-flex;align-items:center;justify-content:center;gap:8px;transition:.2s}.btn:hover{background:#d4d4d4}.btn:disabled{opacity:.5;cursor:not-allowed}.btn i{width:14px;height:14px}.btn.secondary{background:#171717;color:#ddd;border-color:#333}.btn.secondary:hover{background:#242424}
    .preview-area{min-height:260px;display:grid;place-items:center;padding:16px;background:radial-gradient(ellipse at center,#171717 0%,#101010 68%)}.empty{text-align:center;color:#666}.empty .empty-icon{width:48px;height:48px;border:1px dashed #444;border-radius:15px;display:grid;place-items:center;margin:0 auto 12px}.empty i{width:19px;height:19px}.empty strong{display:block;color:#aaa;font-size:11px;font-weight:500}.empty small{display:block;font-size:10px;margin-top:4px}
    #resultImage{max-width:100%;max-height:460px;object-fit:contain;border-radius:7px;display:none;box-shadow:0 12px 40px #0008}
    .result-foot{border-top:1px solid var(--line);padding:11px 14px;display:flex;justify-content:space-between;align-items:center;color:#666;font:9px 'DM Mono',monospace;gap:10px}.result-foot button{border:0;background:none;color:#bbb;font-size:10px;display:flex;align-items:center;gap:5px}.result-foot button:hover{color:#fff}.result-foot i{width:12px;height:12px}
    .console{margin-top:14px;border:1px solid var(--line);background:#0c0c0c;border-radius:12px;overflow:hidden}.console-head{padding:10px 13px;border-bottom:1px solid var(--line);display:flex;justify-content:space-between;color:#777;font:9px 'DM Mono',monospace}.console-body{padding:12px 13px;min-height:48px;color:#777;font:10px 'DM Mono',monospace;white-space:pre-wrap;overflow-wrap:anywhere}.console-body.success{color:#bbb}.console-body.error{color:#e18d8d}
    .upload-note{font-size:10px;color:#666;margin:12px 0 0;line-height:1.6}.hidden{display:none!important}
    footer{border-top:1px solid var(--line);margin-top:46px;padding:20px 0;color:#555;font:10px 'DM Mono',monospace;display:flex;justify-content:space-between;gap:12px}
    .reveal{opacity:0;transform:translateY(12px);transition:opacity .65s ease,transform .65s ease}.reveal.visible{opacity:1;transform:translateY(0)}
    @media(max-width:980px){.layout{grid-template-columns:1fr;gap:0}aside{position:relative;top:auto;height:auto;border-right:0;border-bottom:1px solid var(--line);padding:12px 0}.nav-label,.side-bottom{display:none}.nav{display:flex;overflow:auto;padding:0;gap:5px}.nav button{white-space:nowrap;padding:9px 11px}.nav button i{width:14px}.workspace{grid-template-columns:1fr 1fr}}
    @media(max-width:680px){.topbar{height:58px;padding:0 16px}.top-right .status{display:none}.layout{padding:0 15px}main{padding-top:30px}.hero{padding-bottom:25px}h1{letter-spacing:-1.8px}.tool-grid{grid-template-columns:repeat(2,minmax(0,1fr));gap:8px}.tool-card{min-height:100px;padding:11px}.workspace{grid-template-columns:1fr}.preview-area{min-height:240px}.fields{gap:10px}.hero-meta{gap:12px;flex-wrap:wrap}.section-head{align-items:start;flex-direction:column}.search-wrap{width:100%}footer{flex-direction:column}}
    @media(prefers-reduced-motion:reduce){*{scroll-behavior:auto!important;transition:none!important}.reveal{opacity:1;transform:none}}
  </style>
</head>
<body>
<div class="noise"></div>
<header class="topbar">
  <a class="brand" href="#"><span class="brand-mark"><i data-lucide="moon-star"></i></span>moonlight.id</a>
  <div class="top-right"><span class="status"><span class="dot"></span> CANVAS SYSTEM</span><span>v1.0.0</span></div>
</header>

<div class="layout">
  <aside>
    <p class="nav-label">Workspace</p>
    <nav class="nav">
      <button class="active" data-scroll="generator"><i data-lucide="layout-grid"></i> Generator</button>
      <button data-scroll="workspace"><i data-lucide="sliders-horizontal"></i> Workspace</button>
      <button data-scroll="uploaderInfo"><i data-lucide="cloud-upload"></i> Uploader</button>
    </nav>
    <div class="side-bottom">MOONLIGHT CANVAS<br>MADE FOR CREATORS · 2026</div>
  </aside>

  <main>
    <section class="hero reveal" id="generator">
      <div class="eyebrow">IMAGE GENERATOR / API HUB</div>
      <h1>Create something<br><span>out of the ordinary.</span></h1>
      <p>A minimal canvas for generating social media edits, chat concepts and custom visuals. Choose a tool, customize the parameters, and generate.</p>
      <div class="hero-meta"><span><i data-lucide="image"></i> 12 GENERATORS</span><span><i data-lucide="upload-cloud"></i> IMAGE UPLOADER</span><span><i data-lucide="download"></i> BINARY OUTPUT</span></div>
    </section>

    <section class="reveal">
      <div class="section-head"><div><h2>Explore generators</h2><p>Select a generator to configure its parameters.</p></div>
        <div class="search-wrap"><i data-lucide="search"></i><input id="searchTools" placeholder="Search generator..." autocomplete="off"></div>
      </div>
      <div class="tool-grid" id="toolGrid"></div>
    </section>

    <section class="workspace reveal" id="workspace">
      <div class="panel">
        <div class="panel-head"><h3>Generator settings</h3><span id="endpointLabel">SELECT A TOOL</span></div>
        <div class="panel-body">
          <div class="selected-info"><div class="tool-icon"><i data-lucide="wand-sparkles"></i></div><div><strong id="selectedName">Choose a generator</strong><small id="selectedDesc">Your selected tool will appear here.</small></div></div>
          <form id="generatorForm">
            <div class="fields" id="fields"><div class="field full"><p style="color:#666;font-size:11px">Select one of the generators above to get started.</p></div></div>
            <div class="actions"><button class="btn" id="generateBtn" type="submit" disabled><i data-lucide="sparkles"></i> Generate image</button><button class="btn secondary" id="resetBtn" type="button"><i data-lucide="rotate-ccw"></i> Reset</button></div>
          </form>
          <p class="upload-note" id="uploaderInfo">For image URL parameters, use the upload button beside the field. The uploaded image URL will be inserted automatically.</p>
        </div>
      </div>

      <div class="panel">
        <div class="panel-head"><h3>Live preview</h3><span id="previewStatus">AWAITING OUTPUT</span></div>
        <div class="preview-area">
          <div class="empty" id="emptyState"><div class="empty-icon"><i data-lucide="image"></i></div><strong>Your canvas is empty</strong><small>Generated image will appear here.</small></div>
          <img id="resultImage" alt="Generated result preview">
        </div>
        <div class="result-foot"><span id="resultMeta">NO IMAGE GENERATED</span><button id="downloadBtn" disabled><i data-lucide="download"></i> Download</button></div>
      </div>
    </section>

    <section class="console reveal">
      <div class="console-head"><span> <i data-lucide="terminal" style="width:11px;height:11px;vertical-align:-2px"></i> ACTIVITY LOG</span><span id="logTime">READY</span></div>
      <div class="console-body" id="consoleText">moonlight.id initialized. Select a generator to begin.</div>
    </section>

    <footer><span>© 2026 MOONLIGHT.ID — CANVAS GENERATOR</span><span>DESIGNED IN MONOCHROME.</span></footer>
  </main>
</div>

<script>
const API_BASE = "https://api.nexadev.my.id";
const UPLOADER_URL = "https://clooud.my.id/uploder/";

const tools = [
  {id:"fakeffduo",name:"Fake FF Duo",desc:"Create a Free Fire duo-style visual.",icon:"users",path:"/fakeffduo",fields:[
    {key:"nickname1",label:"Nickname 1",value:"nexa",placeholder:"First nickname"},
    {key:"nickname2",label:"Nickname 2",value:"nexaa",placeholder:"Second nickname"}]},
  {id:"wmp1",name:"WMP 1",desc:"Generate a WMP text composition.",icon:"message-square",path:"/wmp1",fields:[
    {key:"text",label:"Text sequence",value:"ngapain cemburu|kan|cuman sebatas|teman",placeholder:"Use | to separate lines",full:true}]},
  {id:"wmp2",name:"WMP 2",desc:"Alternative WMP text composition.",icon:"messages-square",path:"/wmp2",fields:[
    {key:"text",label:"Text sequence",value:"ngapain cemburu|kan|cuman sebatas|teman",placeholder:"Use | to separate lines",full:true}]},
  {id:"nokia",name:"Nokia",desc:"Make a classic Nokia message visual.",icon:"smartphone",path:"/nokia",fields:[
    {key:"text",label:"Message",value:"kata-kata hari ini",full:true},
    {key:"from",label:"From",value:"nexa"},
    {key:"date",label:"Date",value:"08/06/2026"},
    {key:"time",label:"Time",value:"12:00"},
    {key:"title",label:"Title",value:"nexa"}]},
  {id:"iqc",name:"IQC",desc:"Create an iPhone-style quote image.",icon:"message-circle",path:"/api/canvas/iqc",fields:[
    {key:"text",label:"Message",value:"Tess wok",full:true}]},
  {id:"ttqc",name:"TikTok QC",desc:"TikTok-style quote with profile image.",icon:"video",path:"/ttqc",fields:[
    {key:"url",label:"Image URL",value:"",placeholder:"Upload or paste image URL",type:"url",upload:true,full:true},
    {key:"name",label:"Display name",value:"NexaDev"},
    {key:"text",label:"Message",value:"halo gua nexa",full:true}]},
  {id:"fakeff",name:"Fake FF Solo",desc:"Create a solo Free Fire-style visual.",icon:"user-round",path:"/fakeff",fields:[
    {key:"usn",label:"Username",value:"NexaDev",full:true}]},
  {id:"iqcdark",name:"IQC Dark",desc:"Dark chat quote with image and time.",icon:"moon",path:"/iqc-dark",fields:[
    {key:"text",label:"Message",value:"aku lucu gak?",full:true},
    {key:"time",label:"Time",value:"01.27"},
    {key:"url",label:"Image URL",value:"",placeholder:"Upload or paste image URL",type:"url",upload:true,full:true}]},
  {id:"igstory",name:"Instagram Story",desc:"Story mockup with photo and avatar.",icon:"instagram",path:"/igstory-img",fields:[
    {key:"photo",label:"Story photo URL",value:"",placeholder:"Upload or paste photo URL",type:"url",upload:true,full:true},
    {key:"avatar",label:"Avatar URL",value:"",placeholder:"Upload or paste avatar URL",type:"url",upload:true,full:true},
    {key:"usn",label:"Username",value:"nexadev"},
    {key:"name",label:"Display name",value:"Nexa"}]},
  {id:"fakecall",name:"Fake Call",desc:"Create a mock incoming call screen.",icon:"phone-call",path:"/fakecall",fields:[
    {key:"ppurl",label:"Profile image URL",value:"",placeholder:"Upload or paste image URL",type:"url",upload:true,full:true},
    {key:"name",label:"Caller name",value:"NexaDev"},
    {key:"duration",label:"Call duration",value:"19.45"}]},
  {id:"qcwaimg",name:"QCWA Image",desc:"WhatsApp-style quote with image.",icon:"image",path:"/qcwa",fields:[
    {key:"usn",label:"Username",value:"raja iblis"},
    {key:"phone",label:"Phone",value:"6287876034799"},
    {key:"pp",label:"Profile image URL",value:"",placeholder:"Upload or paste image URL",type:"url",upload:true,full:true},
    {key:"text",label:"Message",value:"btw ini my bini gw",full:true},
    {key:"mode",label:"Mode",value:"light",options:["light","dark"]},
    {key:"tag",label:"Tag",value:"ara-ara"},
    {key:"img",label:"Attached image URL",value:"",placeholder:"Upload or paste image URL",type:"url",upload:true,full:true}]},
  {id:"qcwa",name:"QCWA",desc:"WhatsApp-style quote without attachment.",icon:"message-square-text",path:"/qcwa",fields:[
    {key:"usn",label:"Username",value:"raja iblis"},
    {key:"phone",label:"Phone",value:"6287876034799"},
    {key:"pp",label:"Profile image URL",value:"",placeholder:"Upload or paste image URL",type:"url",upload:true,full:true},
    {key:"text",label:"Message",value:"btw ini my bini gw",full:true},
    {key:"mode",label:"Mode",value:"light",options:["light","dark"]},
    {key:"tag",label:"Tag",value:"ara-ara"}]}
];

let activeTool = null, currentObjectUrl = null, currentBlob = null;
const $ = id => document.getElementById(id);
const grid = $("toolGrid");

function iconRefresh(){ if(window.lucide) lucide.createIcons(); }
function log(message,type="success"){
  $("consoleText").textContent = message;
  $("consoleText").className = "console-body " + type;
  $("logTime").textContent = new Date().toLocaleTimeString("id-ID");
}
function renderTools(filter=""){
  grid.innerHTML = "";
  tools.filter(t => (t.name+" "+t.desc).toLowerCase().includes(filter.toLowerCase())).forEach(t=>{
    const b=document.createElement("button"); b.type="button"; b.className="tool-card"+(activeTool?.id===t.id?" selected":"");
    b.innerHTML=`<span class="arrow"><i data-lucide="arrow-up-right"></i></span><span class="tool-icon"><i data-lucide="${t.icon}"></i></span><strong>${t.name}</strong><small>${t.desc}</small>`;
    b.addEventListener("click",()=>selectTool(t.id)); grid.appendChild(b);
  });
  iconRefresh();
}
function selectTool(id){
  activeTool=tools.find(t=>t.id===id); if(!activeTool)return;
  $("selectedName").textContent=activeTool.name;
  $("selectedDesc").textContent=activeTool.desc;
  $("endpointLabel").textContent=activeTool.path;
  $("generateBtn").disabled=false;
  $("fields").innerHTML="";
  activeTool.fields.forEach(f=>{
    const wrap=document.createElement("div"); wrap.className="field"+(f.full?" full":"");
    const label=document.createElement("label"); label.innerHTML=`<span>${f.label}</span><em>${f.key}</em>`; wrap.appendChild(label);
    let control;
    if(f.options){
      control=document.createElement("select"); f.options.forEach(v=>{const o=document.createElement("option");o.value=v;o.textContent=v;control.appendChild(o)});control.value=f.value;
    }else{
      control=document.createElement("input");control.type=f.type||"text";control.value=f.value??"";control.placeholder=f.placeholder||"Enter "+f.label.toLowerCase();
    }
    control.id="field_"+f.key;control.name=f.key;wrap.appendChild(control);
    if(f.upload){
      const row=document.createElement("div");row.className="url-row";row.appendChild(control);
      const upload=document.createElement("button");upload.type="button";upload.className="upload-btn";upload.innerHTML='<i data-lucide="upload"></i> Upload';
      const file=document.createElement("input");file.type="file";file.accept="image/*";file.className="hidden";
      upload.addEventListener("click",()=>file.click());
      file.addEventListener("change",()=>{if(file.files[0])uploadImage(file.files[0],control,upload)});
      row.appendChild(upload);row.appendChild(file);wrap.appendChild(row);
    }
    $("fields").appendChild(wrap);
  });
  renderTools($("searchTools").value); iconRefresh();
  log(`${activeTool.name} selected. Configure the fields and press Generate image.`);
}
async function uploadImage(file,input,button){
  const old=button.innerHTML;button.disabled=true;button.textContent="Uploading...";
  try{
    const formData=new FormData();formData.append("files[]",file);
    const response=await fetch(UPLOADER_URL,{method:"POST",body:formData});
    if(!response.ok)throw new Error("Uploader returned HTTP "+response.status);
    const data=await response.json();
    if(!data.success||!data.files?.[0]?.url)throw new Error(data.message||"Uploader did not return an image URL.");
    input.value=data.files[0].url;
    log(`Upload complete: ${data.files[0].name}\nURL inserted into ${input.name}.`);
  }catch(err){log("Upload failed: "+err.message+"\nCheck your connection and uploader CORS settings.","error");}
  finally{button.disabled=false;button.innerHTML=old;iconRefresh();}
}
function buildUrl(){
  const url=new URL(API_BASE+activeTool.path);
  activeTool.fields.forEach(f=>{
    const el=$("field_"+f.key);const value=el?.value.trim();
    if(value)url.searchParams.set(f.key,value);
  });
  return url.toString();
}
$("generatorForm").addEventListener("submit",async e=>{
  e.preventDefault();if(!activeTool)return;
  const url=buildUrl();const btn=$("generateBtn");btn.disabled=true;btn.innerHTML='<i data-lucide="loader-circle"></i> Generating...';iconRefresh();
  $("previewStatus").textContent="PROCESSING";log("Requesting image...\n"+url);
  try{
    const response=await fetch(url,{method:"GET"});
    if(!response.ok)throw new Error(`API returned HTTP ${response.status}`);
    const contentType=response.headers.get("content-type")||"";
    if(contentType.includes("application/json")||contentType.includes("text/")){
      const body=await response.text();throw new Error("API returned text/JSON instead of an image binary:\n"+body.slice(0,500));
    }
    const blob=await response.blob();
    if(!blob.size)throw new Error("The API returned an empty file.");
    if(currentObjectUrl)URL.revokeObjectURL(currentObjectUrl);
    currentBlob=blob;currentObjectUrl=URL.createObjectURL(blob);
    $("resultImage").src=currentObjectUrl;$("resultImage").style.display="block";$("emptyState").style.display="none";
    $("downloadBtn").disabled=false;$("previewStatus").textContent="IMAGE READY";
    $("resultMeta").textContent=`${(blob.type||"image").toUpperCase()} · ${(blob.size/1024).toFixed(1)} KB`;
    log(`Image generated successfully.\nType: ${blob.type||"unknown"}\nSize: ${blob.size.toLocaleString()} bytes\nEndpoint: ${activeTool.path}`);
  }catch(err){
    $("previewStatus").textContent="REQUEST FAILED";
    log("Generation failed: "+err.message+"\n\nIf this is a CORS error, the API server must allow requests from this website. A browser-only HTML page cannot bypass CORS.","error");
  }finally{btn.disabled=false;btn.innerHTML='<i data-lucide="sparkles"></i> Generate image';iconRefresh();}
});
$("downloadBtn").addEventListener("click",()=>{
  if(!currentObjectUrl||!currentBlob)return;
  const a=document.createElement("a");a.href=currentObjectUrl;a.download=`moonlight-${activeTool?.id||"image"}-${Date.now()}.${extensionFor(currentBlob.type)}`;
  document.body.appendChild(a);a.click();a.remove();
});
function extensionFor(type){return ({ "image/jpeg":"jpg","image/png":"png","image/webp":"webp","image/gif":"gif" })[type]||"png";}
$("resetBtn").addEventListener("click",()=>{if(activeTool)selectTool(activeTool.id);log("Form reset to default values.");});
$("searchTools").addEventListener("input",e=>renderTools(e.target.value));
document.querySelectorAll(".nav button").forEach(b=>b.addEventListener("click",()=>{
  document.querySelectorAll(".nav button").forEach(x=>x.classList.remove("active"));b.classList.add("active");
  document.getElementById(b.dataset.scroll)?.scrollIntoView({behavior:"smooth",block:"start"});
}));
const observer=new IntersectionObserver(entries=>entries.forEach(entry=>{if(entry.isIntersecting){entry.target.classList.add("visible");observer.unobserve(entry.target)}}),{threshold:.08});
document.querySelectorAll(".reveal").forEach(el=>observer.observe(el));
renderTools();iconRefresh();
</script>
</body>
</html>
