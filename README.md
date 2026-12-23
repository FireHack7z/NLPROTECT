NULLPROTECT — FICHE PRODUIT BOUTIQUE
Version : 5.4.0-rc26
Éditeur : NULLZ1N
Prix : Gratuit
Licence : MIT
Statut : Release Candidate

============================================================
1. CONTENU PRODUIT
============================================================

NOM DU PRODUIT
NULLPROTECT — Cryptographic Protection Engine

ACCROCHE
Un moteur cryptographique multi-langage conçu pour les développeurs.

DESCRIPTION COURTE
NULLPROTECT rassemble des fonctions de chiffrement authentifié, de protection de fichiers, de dérivation de clés, de signatures numériques et d'intégration de mécanismes post-quantiques. Le projet fournit des SDK pour Python, PHP, C++, C# et Rust, avec des niveaux de fonctionnalités et de validation qui varient selon le langage.

DESCRIPTION LONGUE
Développé par NULLZ1N, NULLPROTECT est une bibliothèque cryptographique modulaire destinée à être intégrée dans des applications et des projets logiciels.

Le projet propose notamment :
- Une enveloppe de messages V4 à chiffrement authentifié, disponible dans les cinq SDK.
- NPV5FILE, un format de chiffrement de fichiers par blocs avec authentification de l'en-tête, des blocs, des compteurs et du marqueur final.
- FULL35, un orchestrateur Python proposant un profil MAXIMUM à 13 couches de protection du contenu.
- Des fonctions de dérivation et de protection des secrets, dont Argon2id, HKDF, PBKDF2 et scrypt selon le SDK.
- Des API de hachage, HMAC, chiffrement AEAD, signatures, échange de clés et mécanismes post-quantiques selon les fournisseurs disponibles.
- Un cycle de vie de coffre utilisateur en Python : clés DEK multiples, protection AES-256-GCM, rotation du secret maître par re-protection des clés et fonctions de récupération.

SDK DISPONIBLES
Python · PHP · C++ · C# · Rust

POINTS À CONNAÎTRE
Les SDK ne sont pas encore équivalents en fonctionnalités. FULL35 et le cycle de vie User Vault sont des fonctionnalités de référence Python. Les tests d'interopérabilité NPV5FILE sont exercés localement pour Python↔PHP et Python↔C++; les validations d'exécution C# et Rust restent en attente de CI hébergée. Le projet est une Release Candidate et n'a pas fait l'objet d'un audit cryptographique indépendant.

POUR QUI ?
- Développeurs et ingénieurs logiciels.
- Créateurs d'applications, d'API et de services SaaS.
- Équipes souhaitant étudier ou intégrer des primitives cryptographiques via une bibliothèque multi-langage.

PRIX ET LICENCE
Gratuit — Licence MIT.
La licence MIT autorise notamment l'utilisation, la modification et la redistribution, y compris commerciale, sous réserve de conserver les mentions de copyright et de licence.

AVERTISSEMENT
NULLPROTECT 5.4.0-rc26 est une version candidate. Le projet n'est ni certifié ni audité indépendamment et n'est pas approuvé comme unique frontière de sécurité pour des données de production à forte valeur. Lire SECURITY.md avant tout déploiement.

============================================================
2. TUTORIEL RAPIDE — PYTHON
============================================================

Prérequis : Python 3.10 ou supérieur. Les dépendances et prérequis natifs exacts sont décrits dans docs/BUILD.md.

Installation depuis le dépôt extrait :

    python -m venv .venv

Linux / macOS :
    source .venv/bin/activate

Windows PowerShell :
    .venv\Scripts\Activate.ps1

Installation du SDK Python :
    python -m pip install --upgrade pip
    python -m pip install -e ./python

Exemple d'utilisation — consulter les exemples fournis dans le paquet :
    examples/python_example.py
    examples/python_v5_example.py

Lancer les tests disponibles sur la machine :
    ./tests/run_all.sh

Le script de test indique les composants optionnels ignorés lorsque les toolchains correspondantes ne sont pas installées. Consulter docs/BUILD.md pour les instructions complètes.

============================================================
3. MISE EN PAGE WEB — BLOC HTML/CSS AUTONOME
============================================================

Remplacer le chemin de l'image par l'URL de l'image carrée téléversée dans la boutique :
    NULLPROTECT-image-boutique-carre.png

Le bloc ci-dessous peut être intégré dans une page produit. Adapter les liens de téléchargement et de documentation à ceux de votre boutique.

------------------------------------------------------------
HTML + CSS
------------------------------------------------------------

<style>
.np-product{--np-red:#ed1028;--np-black:#090909;--np-muted:#a5a5a5;max-width:1080px;margin:0 auto;color:#f5f5f5;background:#090909;font-family:Inter,Arial,sans-serif;border:1px solid #252525}
.np-hero{display:grid;grid-template-columns:minmax(220px,360px) 1fr;gap:36px;align-items:center;padding:32px}
.np-cover{display:block;width:100%;aspect-ratio:1/1;object-fit:cover;background:#000;border:1px solid #292929}
.np-kicker{font-size:12px;letter-spacing:.18em;text-transform:uppercase;color:var(--np-red);font-weight:700}
.np-title{font-size:clamp(30px,5vw,54px);line-height:1;margin:12px 0;letter-spacing:-.04em}
.np-title span{color:var(--np-red)}
.np-subtitle{color:#c8c8c8;letter-spacing:.12em;text-transform:uppercase;font-size:12px}
.np-desc{color:#d0d0d0;line-height:1.7;max-width:620px}
.np-meta{display:flex;flex-wrap:wrap;gap:9px;margin:20px 0}
.np-tag{border:1px solid #383838;padding:7px 10px;font-size:12px;color:#ddd}
.np-price{font-size:30px;font-weight:800;margin:18px 0 4px}
.np-price small{font-size:13px;color:var(--np-muted);font-weight:400}
.np-button{display:inline-block;background:var(--np-red);color:#fff;text-decoration:none;padding:13px 22px;font-weight:700;margin-top:12px}
.np-section{padding:26px 32px;border-top:1px solid #292929}
.np-section h2{font-size:19px;margin:0 0 14px}
.np-grid{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:12px}
.np-item{border:1px solid #292929;padding:16px;color:#d5d5d5;line-height:1.55}
.np-item strong{display:block;color:#fff;margin-bottom:6px}
.np-warning{border-left:3px solid var(--np-red);padding:12px 16px;background:#141414;color:#c9c9c9;line-height:1.6}
.np-footer{padding:18px 32px;color:#999;font-size:12px;border-top:1px solid #292929}
@media(max-width:700px){.np-hero{grid-template-columns:1fr;padding:20px}.np-cover{max-width:320px;margin:auto}.np-section{padding:22px 20px}.np-grid{grid-template-columns:1fr}.np-footer{padding:18px 20px}}
</style>

<section class="np-product">
  <div class="np-hero">
    <img class="np-cover" src="NULLPROTECT-image-boutique-carre.png" alt="NULLPROTECT — Cryptographic Protection Engine">
    <div>
      <div class="np-kicker">NULLZ1N / Développement logiciel</div>
      <h1 class="np-title">NULL<span>PROTECT</span></h1>
      <div class="np-subtitle">Cryptographic Protection Engine</div>
      <p class="np-desc">Un moteur cryptographique modulaire pour développeurs. Chiffrement authentifié, protection de fichiers et API cryptographiques dans cinq écosystèmes de développement.</p>
      <div class="np-meta">
        <span class="np-tag">Version 5.4.0-rc26</span>
        <span class="np-tag">Python · PHP · C++ · C# · Rust</span>
        <span class="np-tag">Licence MIT</span>
      </div>
      <div class="np-price">Gratuit <small>— téléchargement libre</small></div>
      <a class="np-button" href="#telechargement">Télécharger gratuitement</a>
    </div>
  </div>

  <div class="np-section">
    <h2>Une boîte à outils cryptographique multi-langage</h2>
    <div class="np-grid">
      <div class="np-item"><strong>Enveloppe V4</strong>Format de messages authentifié implémenté dans les cinq SDK.</div>
      <div class="np-item"><strong>NPV5FILE</strong>Chiffrement de fichiers par blocs avec authentification des données.</div>
      <div class="np-item"><strong>FULL35</strong>Orchestrateur Python de référence avec profil MAXIMUM à 13 couches.</div>
      <div class="np-item"><strong>Gestion des secrets</strong>Argon2id, HKDF, PBKDF2, scrypt et HMAC selon les SDK.</div>
      <div class="np-item"><strong>API cryptographiques</strong>Hachage, AEAD, signatures et échange de clés selon les fournisseurs disponibles.</div>
      <div class="np-item"><strong>User Vault</strong>Gestion des clés, rotation et récupération dans l'implémentation Python de référence.</div>
    </div>
  </div>

  <div class="np-section">
    <h2>Installation et documentation</h2>
    <p class="np-desc">Le paquet inclut des exemples, des tests et une documentation de compilation et d'utilisation. Commencer par docs/BUILD.md et les exemples du langage choisi.</p>
    <p id="telechargement"><!-- Remplacer # par l'URL réelle du fichier dans la boutique. --></p>
    <a class="np-button" href="#">Lien de téléchargement à configurer</a>
  </div>

  <div class="np-section">
    <h2>Statut du projet</h2>
    <div class="np-warning"><strong>Release Candidate — RC26.</strong> Les SDK ne sont pas encore équivalents. Certaines fonctions avancées sont Python uniquement et les validations C# / Rust restent en attente de CI hébergée. NULLPROTECT n'a pas fait l'objet d'un audit cryptographique indépendant et ne doit pas être considéré comme une solution certifiée ou comme unique frontière de sécurité pour des données de production à forte valeur.</div>
  </div>
  <div class="np-footer">© 2026 NULLZ1N / NULLPROTECT contributors · Licence MIT · Version 5.4.0-rc26</div>
</section>

============================================================
4. SEO — MÉTADONNÉES CONSEILLÉES
============================================================

Titre SEO : NULLPROTECT 5.4.0 RC26 — Moteur cryptographique gratuit | NULLZ1N

Meta description : Découvrez NULLPROTECT, un moteur cryptographique open source sous licence MIT avec SDK Python, PHP, C++, C# et Rust. Chiffrement authentifié, protection de fichiers et API cryptographiques.

Mots-clés : NULLPROTECT, NULLZ1N, cryptographie, chiffrement, bibliothèque cryptographique, Python, PHP, C++, C#, Rust, NPV5FILE, Argon2id, open source.

IMAGE PRODUIT
Nom conseillé : NULLPROTECT-image-boutique-carre.png
Format : PNG carré — 1:1
Usage : vignette de boutique, fiche produit, catalogue et aperçu social.

FIN DE LA FICHE PRODUIT
