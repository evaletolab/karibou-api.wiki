# Plusieurs techniques pour convertir le site en anglais,
> Il faut tenir compte de l'API et du frontend! Une solution pour les deux serait idéale

* google translate API or widget https://cloud.google.com/translate/v2/getting_started?csw=1
 * Avec GG translate on peut convertir dynamiquement tous les strings qui sont lié à un produit, un commentaire, une boutique et qui ne dépendent pas au build de l'application.
* utiliser gettext GPL version web https://github.com/rubenv/angular-gettext pour tous les string qui proviennent de l'application.
 * avec un outil de traduction des POT,
 * http://poedit.net/ (GPL)
 * http://pootle.translatehouse.org/ (GPL)
 * https://www.transifex.com/ (très bien mais payant)
 * https://localise.biz/free/poeditor

* Ghost workflow, https://github.com/TryGhost/Ghost/issues/5345