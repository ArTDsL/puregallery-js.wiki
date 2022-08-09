## Using 2 (or more) Galleries in the Same Page

```html
<!DOCTYPE html>
<html>
	<head>
		<!-- CSS -->
		<link rel="stylesheet" type="text/css" href="dist/puregallery.min.css">
	</head>
	<body>
		<div id="puregallery" data-pg-gallery="1" data-pg-size="800x600">
			<div class="puregallery-image" data-pg-pos="1" data-pg-img="https://images.ecycle.com.br/wp-content/uploads/2021/05/20195924/o-que-e-paisagem.jpg" data-pg-gid="1"></div>
			<div class="puregallery-image" data-pg-pos="2" data-pg-img="https://www.estudokids.com.br/wp-content/uploads/2020/02/o-que-e-paisagem-1200x675.jpg" data-pg-gid="1"></div>
		</div>
		<div id="puregallery" data-pg-gallery="2" data-pg-size="1200x700">
			<div class="puregallery-image" data-pg-pos="1" data-pg-img="https://www.queroviajarmais.com/wp-content/uploads/2020/08/lago-louise.jpg" data-pg-gid="2"></div>
			<div class="puregallery-image" data-pg-pos="2" data-pg-img="https://img.freepik.com/fotos-gratis/paisagem-de-nevoeiro-matinal-e-montanhas-com-baloes-de-ar-quente-ao-nascer-do-sol_335224-794.jpg?w=2000" data-pg-gid="2"></div>
		</div>
		<!-- JS -->
		<script type="text/javascript" src="dist/puregallery.min.js"></script>
		<script type="text/javascript">load_puregallery();</script>
	</body>
</html>
```