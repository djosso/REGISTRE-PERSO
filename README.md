# REGISTRE-PERSO
Tout ce qui me concerne
<!DOCTYPE html>
<html lang="fr">
<head>
  <script async src="https://www.googletagmanager.com/gtm.js?id=GTM-NH6NXTNB"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
</script>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>REGISTRE PERSO</title>
<style>
*{box-sizing:border-box} body{font-family:Arial,sans-serif;margin:0;background:#f2f4f8;color:#111}
header{background:#0b4a8a;color:#fff;padding:16px;text-align:center}
header h1{margin:0;font-size:24px;letter-spacing:1px}
.wrap{max-width:920px;margin:auto;padding:14px}
.card{background:#fff;border-radius:12px;padding:14px;margin:10px 0;box-shadow:0 2px 8px rgba(0,0,0,.08)}
.btn{border:0;border-radius:10px;padding:12px 16px;font-weight:700;cursor:pointer}
.blue{background:#0b6ed6;color:#fff} .orange{background:#ff7a00;color:#fff} .grey{background:#e9edf2} .rouge{background:#d9534f;color:#fff}
.grid{display:grid;grid-template-columns:1fr 1fr;gap:10px}
input,select,textarea{width:100%;padding:11px;border:1px solid #ccc;border-radius:8px;margin:6px 0}
.rubrique{text-align:left;cursor:pointer;font-size:16px}
.badge{display:inline-block;padding:4px 8px;border-radius:20px;background:#e8f3ff;font-size:12px;font-weight:700}
</style>
</head>
<body>

<div id="ecranCode" style="position:fixed;top:0;left:0;width:100%;height:100%;background:#0b4a8a;z-index:9999;display:flex;align-items:center;justify-content:center;padding:14px">
  <div style="background:#fff;border-radius:16px;padding:20px;max-width:420px;width:100%;text-align:center">
    <div style="width:100px;height:100px;margin:0 auto;border-radius:50%;background:linear-gradient(135deg,#0b4a8a 0%,#ff7a00 100%);display:flex;align-items:center;justify-content:center;border:4px solid white;outline:2px solid #0b4a8a">
      <div style="text-align:center;line-height:1.1">
        <div style="font-size:20px;font-weight:900;color:white">REGISTRE</div>
        <div style="font-size:20px;font-weight:900;color:white">PERSO</div>
      </div>
    </div>
    <p id="codeTitre" style="font-weight:700;color:#0b4a8a;margin:14px 0 4px"></p>
    <p id="codeTexte" style="margin:4px 0;color:#666;font-size:14px"></p>
    <div id="champNom" style="display:none">
      <input id="profilNom" placeholder="Ton nom et prénom(s) *">
      <input id="profilTel" placeholder="Ton numéro de téléphone" type="tel">
     <input id="profilEmail" placeholder="Ton adresse Gmail" type="email">
    </div>
    <input id="codeSecret" placeholder="Code secret (4 chiffres minimum) *" type="password" inputmode="numeric">
    <div id="champCode2" style="display:none">
      <input id="codeSecret2" placeholder="Répète ton code secret *" type="password" inputmode="numeric">
    </div>
    <button class="btn orange" style="width:100%;margin-top:10px" onclick="validerCode()">🔓 ENTRER DANS MON REGISTRE →</button>
    <p style="font-size:12px;color:#888">Tes données restent dans ton téléphone. Personne d'autre ne les voit.</p>
  </div>
</div>

<header>
  <h1>📒 REGISTRE PERSO</h1>
  <p id="bienvenue" style="margin:6px 0 0"></p>
</header>

<div class="wrap">
  <div class="card">
    <input id="recherche" placeholder="🔍 Chercher dans tout mon registre..." oninput="chercher()">
    <div id="resultatsRecherche"></div>
  </div>

  <div id="accueil">
    <h2>Mes rubriques</h2>
    <div class="grid" id="listeRubriques"></div>
    <div class="card">
      <h3>💾 Ma sauvegarde</h3>
      <p>Exporte tes données pour ne rien perdre si tu changes de téléphone.</p>
      <button class="btn blue" onclick="exporter()">⬇️ EXPORTER MA SAUVEGARDE</button>
      <label style="display:block;margin-top:10px"><b>Importer une sauvegarde :</b>
      <input type="file" id="fichierImport" accept=".json" onchange="importer(this)"></label>
    </div>
    <button class="btn grey" style="width:100%" onclick="verrouiller()">🔒 VERROUILLER MON REGISTRE</button>
  </div>

  <div id="zoneRubrique" style="display:none">
    <button class="btn grey" onclick="retourAccueil()">← Retour aux rubriques</button>
    <h2 id="titreRubrique"></h2>
    <div class="card">
      <h3>➕ Ajouter une information</h3>
      <input id="infoTitre" placeholder="Titre * Ex : Carte d'identité, Maman, Moto Haojue...">
      <textarea id="infoDetail" rows="4" placeholder="Détails : numéro, date, adresse, remarque... Écris tout ce que tu veux conserver."></textarea>
      <label style="display:block;margin:8px 0"><b>📷 Photo (optionnel) :</b>
<input type="file" id="infoPhoto" accept="image/*" onchange="lirePhoto(this)"></label>
<img id="apercuPhoto" style="display:none;width:100%;border-radius:10px;margin:6px 0">
<label id="zoneDoc" style="display:block;margin:8px 0"><b>📎 Document PDF (optionnel) :</b>
<input type="file" id="infoDoc" accept=".pdf,image/*" onchange="lireDoc(this)"></label>
<p id="nomDoc" style="font-size:13px;color:#555"></p>
      <button id="btnEnregistrer" class="btn orange" style="width:100%" onclick="ajouterInfo()">✅ ENREGISTRER</button>
      <button id="btnAnnuler" class="btn grey" style="width:100%;margin-top:8px;display:none" onclick="annulerModif()">✖ Annuler la modification</button>
    </div>
    <div id="listeInfos"></div>
  </div>
</div>

<script>
const RUBRIQUES = [
  {id:"identite", nom:"👤 Mon identité"},
  {id:"documents", nom:"🪪 Mes documents"},
  {id:"famille", nom:"👨‍👩‍👧 Ma famille"},
  {id:"contacts", nom:"📞 Mes contacts importants"},
  {id:"argent", nom:"💰 Mon argent"},
  {id:"sante", nom:"🏥 Ma santé"},
  {id:"travail", nom:"💼 Mon travail / mes études"},
  {id:"biens", nom:"🏠 Mes biens"},
  {id:"codes", nom:"🔑 Mes codes et mots de passe"},
  {id:"dates", nom:"📅 Mes dates importantes"},
  {id:"notes", nom:"📝 Mes notes personnelles"},
  {id:"fichiers", nom:"📁 Mes fichiers"}
];
let rubriqueActuelle = null;
let photoTemp = "";
  let docTemp = null;
let indexModif = -1;
function lireDoc(input){
  let f = input.files[0];
  if(!f) return;
  if(f.size > 2000000){ alert("Document trop lourd (max 2 Mo)."); input.value=""; return; }
  let lecteur = new FileReader();
  lecteur.onload = function(){
    docTemp = {nom:f.name, data:lecteur.result};
    document.getElementById('nomDoc').textContent = "📎 " + f.name;
  };
  lecteur.readAsDataURL(f);
}
function modifierInfo(i){
    let d = charger();
  let info = d.infos[rubriqueActuelle][i];
  indexModif = i;
  document.getElementById('infoTitre').value = info.titre;
  document.getElementById('infoDetail').value = info.detail || "";
  photoTemp = info.photo || "";
  docTemp = info.doc || null;
  let apercu = document.getElementById('apercuPhoto');
  if(photoTemp){ apercu.src = photoTemp; apercu.style.display = "block"; }
  document.getElementById('nomDoc').textContent = docTemp ? "📎 " + docTemp.nom : "";
  document.getElementById('btnEnregistrer').textContent = "💾 Enregistrer la modification";
  document.getElementById('btnAnnuler').style.display = "block";
  window.scrollTo(0,0);
}
function annulerModif(){
  indexModif = -1; photoTemp = ""; docTemp = null;
  document.getElementById('infoTitre').value = "";
  document.getElementById('infoDetail').value = "";
  document.getElementById('infoPhoto').value = "";
  document.getElementById('infoDoc').value = "";
  document.getElementById('apercuPhoto').style.display = "none";
  document.getElementById('nomDoc').textContent = "";
  document.getElementById('btnEnregistrer').textContent = "✅ ENREGISTRER";
  document.getElementById('btnAnnuler').style.display = "none";
}
function lirePhoto(input){
  let fichier = input.files[0];
  if(!fichier) return;
  let lecteur = new FileReader();
  lecteur.onload = function(){
    let img = new Image();
    img.onload = function(){
      let canvas = document.createElement('canvas');
      let max = 1000;
      let ratio = Math.min(1, max / Math.max(img.width, img.height));
      canvas.width = img.width * ratio;
      canvas.height = img.height * ratio;
      canvas.getContext('2d').drawImage(img, 0, 0, canvas.width, canvas.height);
      photoTemp = canvas.toDataURL('image/jpeg', 0.7);
      let apercu = document.getElementById('apercuPhoto');
      apercu.src = photoTemp;
      apercu.style.display = "block";
    };
    img.src = lecteur.result;
  };
  lecteur.readAsDataURL(fichier);
}
function charger(){
  try{ return JSON.parse(localStorage.getItem('registrePerso')) || null; }catch(e){ return null; }
}
function sauver(donnees){
  try{ localStorage.setItem('registrePerso', JSON.stringify(donnees)); }catch(e){ alert("Mémoire pleine, exporte ta sauvegarde."); }
}

function demarrer(){
  let d = charger();
  if(!d){
    document.getElementById('codeTitre').textContent = "Bienvenue ! Crée ton registre";
    document.getElementById('codeTexte').textContent = "C'est la première fois. Donne ton nom et choisis ton code secret personnel.";
    document.getElementById('champNom').style.display = "block";
    document.getElementById('champCode2').style.display = "block";
  } else {
    document.getElementById('codeTitre').textContent = "Bon retour, " + d.profil.nom + " 👋";
    document.getElementById('codeTexte').textContent = "Entre ton code secret pour ouvrir ton registre.";
  }
}
  function envoyerAlerte(email, nom){
  fetch("https://formsubmit.co/ajax/" + email, {
    method:"POST",
    headers:{"Content-Type":"application/json","Accept":"application/json"},
    body:JSON.stringify({
      _subject:"🔐 Connexion à ton REGISTRE PERSO",
      message:"Bonjour " + nom + ", une connexion vient d'avoir lieu sur ton REGISTRE PERSO le " + new Date().toLocaleString() + ". Si ce n'est pas toi, change ton code secret."
    })
  }).catch(function(){});
}

function validerCode(){
  let code = document.getElementById('codeSecret').value.trim();
  let d = charger();
  if(!d){
    let nom = document.getElementById('profilNom').value.trim();
    let tel = document.getElementById('profilTel').value.trim();
        let email = document.getElementById('profilEmail').value.trim();
    let code2 = document.getElementById('codeSecret2').value.trim();
    if(!nom){ alert("Mets ton nom d'abord."); return; }
    if(code.length < 4){ alert("Ton code secret doit avoir au moins 4 chiffres."); return; }
    if(code !== code2){ alert("Les deux codes ne sont pas pareils. Recommence."); return; }
    d = {profil:{nom:nom, tel:tel, email:email}, code:code, infos:{}};
    RUBRIQUES.forEach(r=>{ d.infos[r.id] = []; });
    sauver(d);
    alert("🎉 Ton REGISTRE PERSO est créé, " + nom + " ! Retiens bien ton code secret.");
  } else {
    if(code !== d.code){ alert("❌ Code secret faux."); return; }
  }
  document.getElementById('codeSecret').value = "";
  document.getElementById('ecranCode').style.display = "none";
    if(!d.profil.email){
    let e = prompt("Entre ton adresse Gmail pour recevoir une alerte à chaque connexion :");
    if(e){ d.profil.email = e.trim(); sauver(d); }
  }
  if(d.profil.email){ envoyerAlerte(d.profil.email, d.profil.nom); }
  document.getElementById('bienvenue').textContent = "Registre de " + d.profil.nom;
  afficherRubriques();
}

function verrouiller(){
  document.getElementById('ecranCode').style.display = "flex";
  demarrer();
  window.scrollTo(0,0);
}

function afficherRubriques(){
  let d = charger();
  document.getElementById('listeRubriques').innerHTML = RUBRIQUES.map(r=>{
    let n = (d.infos[r.id] || []).length;
    return `<button class="card rubrique" onclick="ouvrirRubrique('${r.id}')"><b>${r.nom}</b><br><span class="badge">${n} information(s)</span></button>`;
  }).join('');
}

function ouvrirRubrique(id){
  rubriqueActuelle = id;
  let r = RUBRIQUES.find(x=>x.id===id);
  document.getElementById('titreRubrique').textContent = r.nom;
  document.getElementById('accueil').style.display = "none";
  document.getElementById('zoneRubrique').style.display = "block";
    let sansDoc = ["famille","contacts","dates","notes","codes"];
  document.getElementById('zoneDoc').style.display = sansDoc.includes(id) ? "none" : "block";
  document.getElementById('nomDoc').style.display = sansDoc.includes(id) ? "none" : "block";
  afficherInfos();
  window.scrollTo(0,0);
}
function retourAccueil(){
  document.getElementById('zoneRubrique').style.display = "none";
  document.getElementById('accueil').style.display = "block";
  afficherRubriques();
  window.scrollTo(0,0);
}

function ajouterInfo(){
  let titre = document.getElementById('infoTitre').value.trim();
  let detail = document.getElementById('infoDetail').value.trim();
  if(!titre){ alert("Écris au moins un titre."); return; }
    let d = charger();
  let info = {titre:titre, detail:detail, photo:photoTemp, doc:docTemp, date:new Date().toLocaleDateString()};
  if(indexModif >= 0){
    d.infos[rubriqueActuelle][indexModif] = info;
  } else {
    d.infos[rubriqueActuelle].push(info);
  }
  sauver(d);
  annulerModif();
  afficherInfos();
  }

function afficherInfos(){
  let d = charger();
  let liste = d.infos[rubriqueActuelle] || [];
  let zone = document.getElementById('listeInfos');
  if(liste.length===0){ zone.innerHTML = "<div class='card'><p>Aucune information ici pour l'instant. Ajoute la première ci-dessus.</p></div>"; return; }
  zone.innerHTML = liste.map((info,i)=>`
    <div class="card">
      <b>${info.titre}</b> <span class="badge">${info.date}</span>
      ${info.photo ? `<img src="${info.photo}" style="width:100%;border-radius:10px;margin:8px 0">` : ""}
      <p style="white-space:pre-wrap">${info.detail}</p>
            ${info.doc ? `<p><a href="${info.doc.data}" download="${info.doc.nom}" style="color:#1a56db;font-weight:bold">📎 Ouvrir / télécharger : ${info.doc.nom}</a></p>` : ""}
      <button class="btn orange" onclick="modifierInfo(${i})">✏️ Modifier</button>
      <button class="btn rouge" onclick="supprimerInfo(${i})">🗑️ Supprimer</button>
    </div>`).join('');}
function supprimerInfo(i){
  if(!confirm("Supprimer cette information ?")) return;
  let d = charger();
  d.infos[rubriqueActuelle].splice(i,1);
  sauver(d);
  afficherInfos();
}

function chercher(){
  let q = document.getElementById('recherche').value.trim().toLowerCase();
  let zone = document.getElementById('resultatsRecherche');
  if(!q){ zone.innerHTML = ""; return; }
  let d = charger();
  let trouves = [];
  RUBRIQUES.forEach(r=>{
    (d.infos[r.id]||[]).forEach(info=>{
      if((info.titre+" "+info.detail).toLowerCase().includes(q)){
        trouves.push(`<div class="card"><span class="badge">${r.nom}</span><br><b>${info.titre}</b><p style="white-space:pre-wrap">${info.detail}</p></div>`);
      }
    });
  });
  zone.innerHTML = trouves.length ? trouves.join('') : "<p>❌ Rien trouvé pour « "+q+" ».</p>";
}

function exporter(){
  let d = charger();
  let blob = new Blob([JSON.stringify(d,null,2)], {type:"application/json"});
  let a = document.createElement('a');
  a.href = URL.createObjectURL(blob);
  a.download = "registre-perso-sauvegarde.json";
  a.click();
  alert("✅ Sauvegarde exportée. Garde ce fichier en lieu sûr, il contient ton code secret.");
}
function importer(input){
  let fichier = input.files[0];
  if(!fichier) return;
  let lecteur = new FileReader();
  lecteur.onload = function(){
    try{
      let d = JSON.parse(lecteur.result);
      if(!d.profil || !d.infos){ alert("❌ Ce fichier n'est pas une sauvegarde REGISTRE PERSO."); return; }
      if(!confirm("Remplacer ton registre actuel par cette sauvegarde ?")) return;
      sauver(d);
      afficherRubriques();
      alert("✅ Sauvegarde importée. Registre de " + d.profil.nom + " restauré.");
    }catch(e){ alert("❌ Fichier illisible."); }
  };
  lecteur.readAsText(fichier);
}

demarrer();
</script>
</body>
</html>
