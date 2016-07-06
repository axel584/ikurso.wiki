La structure est la suivante : 
```
<div class="row">
	<article class="col s12 m10 l7 offset-m1 offset-l1">
		<section id="leciono-kapo">
```
titre
barre de progression dans la leçon (<ul id="progreso">)
```
		</section>
		<section id="leciono-enhavo">
``` 
contenu de la leçon, chaque section commençant par quelque chose comme : 
```
			if ($section=="1") {
			?>
			<section id="section1">
```
sans oublier le 
```
			<?php 
			} // fin section 7
			?>	

```
à la fin de chaque section (par exemple ici pour la 7)

Terminer par la section 
`		<section id="leciono-fino">`
dans laquelle on met le bouton pour terminer / enregistrer les réponses / envoyer au correcteur

Ensuite, c'est fini pour le bloc principal et on passe à la colonne suivante (sommaire) : 
```
	<aside class="col s12 m10 l3 offset-m1 push-l1">								
		<ul class="collapsible" data-collapsible="expandable">
```
et pour terminer on ferme les blocs : 
```
		</ul>				
	</aside>
</div>
```
et on appelle le dlekpiedo
