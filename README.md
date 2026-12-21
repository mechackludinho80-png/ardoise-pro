
<script>
let clients = http://JSON.parse(localStorage.getItem('ardoise') || '[]');
function ajouter(){
let n=document.getElementById('nom').value;
let t=document.getElementById('tel').value;
let m=document.getElementById('montant').value;
if(!n || !m){alert('Mets nom et montant');return}
http://clients.push({nom:n,tel:t,montant:m});
http://localStorage.setItem('ardoise',JSON.stringify(clients));
http://document.getElementById('nom').value='';
http://document.getElementById('tel').value='';
http://document.getElementById('montant').value='';
afficher();
}
function supprimer(i){
http://clients.splice(i,1);
http://localStorage.setItem('ardoise',JSON.stringify(clients));
afficher();
}
function afficher(){
let liste=document.getElementById('liste');
let total=0;
http://liste.innerHTML='';
http://clients.forEach((c,i)=>{
total+=Number(c.montant);
let msg="Salut "+c.nom+", c'est Ardoise Pro. Tu me dois encore "+c.montant+" FCFA. Merci de passer regler stp";
http://liste.innerHTML+='<div class="client"><b>'+c.nom+'</b> - '+c.montant+' FCFA<br><br><a href="https://wa.me/'+c.tel+'?text='+encodeURIComponent(msg)+'"><button class="wa">Rappeler sur WhatsApp</button></a> <button class="paye" onclick="supprimer('+i+')">Paye</button></div>';
});
http://document.getElementById('total').innerText=total;
}
afficher();
</script>
<a href="https://wa.me/2290152178308?text=Bonjour Ardoise Pro, je veux discuter" style="position:fixed;bottom:20px;right:20px;background:#25D366;color:white;padding:15px 18px;border-radius:50px;text-decoration:none;font-weight:bold;box-shadow:0 4px 10px black">💬 Discuter avec moi</a>
</body>
</html>
---


