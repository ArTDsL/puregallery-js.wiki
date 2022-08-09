## Adding the CSS and JS
- We need to add the **.js** and the **.css** in the page that we gonna use **Pure Gallery**, the ***CSS*** file should be add in the **&lt;head&gt;** tag and the ***JS*** file should be add **before** the **body** close tag (**&lt;/body&gt;**).

- - _PS: You can either use the ***.min*** version (that is ***more light***) or the complete version, your choice!_

```html
<!DOCTYPE html>
<html>
	<head>
		<!-- CSS -->
		<link rel="stylesheet" type="text/css" href="dist/puregallery.min.css">
	</head>
	<body>
                <!-- YOUR CONTENT -->
		<!-- JS -->
		<script type="text/javascript" src="dist/puregallery.min.js"></script>
	</body>
</html>
```

## Loading the Pure Gallery
- To load just set the function `load_puregallery();` after the JS **Pure Gallery** Script.

```html
<!DOCTYPE html>
<html>
	<head>
		<!-- CSS -->
		<link rel="stylesheet" type="text/css" href="dist/puregallery.min.css">
	</head>
	<body>
                <!-- YOUR CONTENT -->
		<!-- JS -->
		<script type="text/javascript" src="dist/puregallery.min.js"></script>
                <script type="text/javascript">load_puregallery();</script>
	</body>
</html>
```