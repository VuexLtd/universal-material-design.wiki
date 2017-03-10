To take advantage of theming, you must be using scss.

Firstly import the required functions and mixins into your scss file.
```scss
@import '~@material-design/preact/styles';
```
**NOTE: You can replace `preact` above with the framework you are using (e.g. angular).**

Then to create a theme, you must choose two palettes and assemble them into a theme.
Below is an example using `blue` as the primary palette, and `red` as the accent palette.

```scss
$app-primary: umd-palette(blue);
$app-accent: umd-palette(red);
$app-theme: light-theme($app-primary, $app-accent);

@include material-theme($app-theme);
```

You can also use the dark theme by replacing `light-theme` above with `dark-theme`, e.g.
```scss
$app-primary: umd-palette(blue);
$app-accent: umd-palette(red);
$app-theme: dark-theme($app-primary, $app-accent);

@include material-theme($app-theme);
```

## Color Palettes
The available color palettes can be found in the [material design guidelines](https://material.io/guidelines/style/color.html#color-color-palette).

To use them in your app, take the palette name, lowercase it and replace any spaces with `-`.

For example
```
Red => red
Light Blue => light-blue
```