---
titre: « Délivré » chez le fournisseur d'emails ne veut pas dire reçu — les en-têtes tranchent avant tout correctif
type: lecon
origine: FIBDA CONNECT — 2026-11-28
tags: [email, delivrabilite, diagnostic, production]
---

# « Délivré » chez le fournisseur d'emails ne veut pas dire reçu — les en-têtes tranchent avant tout correctif

**Symptôme.** Un agent du secrétariat (adresse Ymail) n'a jamais reçu son
invitation. La boîte d'envoi de la plateforme : deux envois traités sans
erreur. Brevo : « Délivré » deux fois. J'ai affirmé « il est dans le dossier
Spam » ; une photo du dossier Spam vide est revenue. Même chose chez Outlook
une semaine plus tôt. Gmail, lui, recevait tout.

**Cause.** « Délivré » signifie seulement que le serveur du destinataire a
accepté le message. Yahoo et Microsoft acceptent puis jettent en silence ce
qu'ils jugent douteux. Les en-têtes d'un message reçu chez Gmail
(« Afficher l'original ») ont tranché en deux minutes : SPF, DKIM
(`d=` = notre domaine) et DMARC en PASS. L'authentification était bonne ; la
cause était la réputation (domaine d'une semaine, IP mutualisée du
fournisseur). Ni le DNS, ni le changement de SPF que j'avais d'abord proposé
n'y pouvaient rien.

**Règle.** Devant un email « parti mais pas reçu » : 1) la file de la
plateforme (parti ou non), 2) le journal du fournisseur (accepté ou refusé),
3) **les en-têtes d'un exemplaire reçu ailleurs** (SPF, DKIM et son `d=`,
DMARC). Aucun correctif DNS ni changement de fournisseur avant l'étape 3. Ne
jamais affirmer « c'est dans le spam » sans l'avoir vu.

**Corollaire.** Un parcours dont une étape ne passe que par email a besoin
d'un second canal prévu d'avance (ici : message WhatsApp prêt à copier,
remise du lien en main propre), parce que la réputation d'un domaine neuf se
construit en semaines, pas en heures.

Voir [[lire-la-donnee-avant-l-hypothese]], [[mesurer-l-outil-avant-de-conclure]],
[[une-action-irreversible-a-trois-issues-faite-pas-faite-incertaine]].
