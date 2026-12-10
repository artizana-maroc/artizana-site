# Artizana — Panneau d'administration / لوحة التحكم

## C'est quoi ? / شنو هادا ؟

Le site Artizana est maintenant relié à un **panneau d'administration** simple.
Tu peux changer les produits toi-même : le nom, le prix, la description et **la photo** —
sans toucher au code et sans demander à personne.

الموقع ولى مرتبط بـ**لوحة تحكم** ساهلة: تقدري تبدلي المنتوجات بوحدك — الاسم، الثمن،
الوصف وحتى **التصويرة** — بلا ما تمسي الكود وبلا ما تحتاجي حتى واحد.

## Comment ça marche ? / كيفاش خدام ؟

- Le code du site vit dans un **dépôt Git** (le « repo ») : c'est là que sont rangés
  les pages, les photos et la liste des produits (`data/sacs.json` et `data/sandales.json`).
- **Netlify** surveille ce dépôt : à chaque fois que tu enregistres un changement
  dans le panneau, Netlify **republie le site tout seul** en une minute environ.
- Les nouvelles photos que tu ajoutes partent dans le dossier `assets/uploads`.

- الكود ديال الموقع كاين في **مخزن Git** (الـ«repo»): تمّا كاينين الصفحات والتصاور
  ولائحة المنتوجات.
- **Netlify** كيراقب هاد المخزن: كل مرة كتسجلي شي تبديل في اللوحة،
  كيعاود **ينشر الموقع بوحدو** في دقيقة تقريباً.

## Se connecter / الدخول

1. Ouvre **artizanamaroc.com/admin**
2. Connecte-toi avec ton **e-mail** et le **mot de passe que TU choisis** :
   la première fois, Netlify t'envoie un e-mail d'invitation — clique sur le lien
   dedans et crée ton mot de passe. (Personne d'autre ne connaît ce mot de passe.)
3. Choisis « Sacs » ou « Sandales », clique sur un produit, change ce que tu veux
   (pour la photo : bouton **« Choisir une image » → Téléverser**), puis **Enregistrer / Publish**.

1. دخلي لـ **artizanamaroc.com/admin**
2. تسجلي بـ**الإيميل** ديالك و**كلمة السر اللي كتختاريها نتي**: أول مرة، Netlify
   كيصيفط ليك إيميل فيه دعوة — كليكي على الرابط اللي فيه وخلقي كلمة السر ديالك.
3. اختاري « Sacs » ولا « Sandales »، كليكي على المنتوج، بدلي اللي بغيتي
   (للتصويرة: **Choisir une image** ثم **Téléverser**)، ومن بعد **Enregistrer**.

## Bon à savoir / مزيان تعرفي

- Après l'enregistrement, attends ± 1 minute : le site public se met à jour tout seul.
- Pour **ajouter** un produit : bouton « Ajouter » en bas de la liste, remplis les champs, enregistre.
- Pour **supprimer** un produit : ouvre-le et utilise l'icône de suppression de la liste.
- Si une photo est trop lourde, le site peut être lent : choisis des photos de taille normale (celles du téléphone vont bien).
- Le champ « Lien WhatsApp » peut rester **vide** : le site crée le lien de commande tout seul.

- من بعد التسجيل، تسناي ± دقيقة: الموقع كيتبدل بوحدو.
- باش **تزيدي** منتوج جديد: زري « Ajouter » لتحت في اللائحة، عمري الخانات، وسجلي.
- باش **تحذفي** منتوج: حليه واستعملي أيقونة الحذف.
- خانة « Lien WhatsApp » خليها **خاوية**: الموقع كيخلق رابط الطلب بوحدو.
