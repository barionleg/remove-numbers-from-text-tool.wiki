[Welcome to the basic-source-map-generator wiki!](https://github.com/barionleg/basic-source-map-generator/wiki/Home/)

to minify: http://minify-js.com/

<img width="115" height="25" alt="image" src="https://github.com/user-attachments/assets/e03225a0-18f9-4d5a-9ce8-3fd062b40e05" />

<img width="938" height="344" alt="image" src="https://github.com/user-attachments/assets/3e832fa7-3a61-469f-ba0a-6f5fec230df0" />

locally in generate-custom-source-map.js file I changed names app.js & app.min.js  to my file names remove-numbers.js remove-numbers.min.js & remove-numbers.min.js.map respectivelly


````

const fs = require("fs");
const CustomSourceMapGenerator = require("./custom-source-map-generator");

// Read the content of the minified JavaScript file
const minifiedJsContent = fs.readFileSync("./remove-numbers.min.js", "utf-8");

// Initialize the custom source map generator
const customSourceMapGenerator = new CustomSourceMapGenerator("remove-numbers.min.js");

// Add a mapping for the 'function hello()' part
customSourceMapGenerator.addMapping({
  generated: { line: 1, column: 0 },
  original: { line: 1, column: 0 },
});

// Add a mapping for the 'console.log("Hello, world!");' part
customSourceMapGenerator.addMapping({
  generated: { line: 1, column: 16 },
  original: { line: 2, column: 2 },
});

// Add a mapping for the 'hello();' part
customSourceMapGenerator.addMapping({
  generated: { line: 1, column: 44 },
  original: { line: 4, column: 0 },
});

// Add the original source file and its content
customSourceMapGenerator.addSource(
  "remove-numbers.js",
  fs.readFileSync("./remove-numbers.js", "utf-8")
);

// Generate the source map
const customSourceMap = customSourceMapGenerator.generate();

// Save the source map as an external file
fs.writeFileSync("./remove-numbers.min.js.map", customSourceMap, "utf-8");

console.log("Custom source map generated successfully.");


````

locally in folder of [basic-source-map-generator](https://github.com/barionleg/basic-source-map-generator/) repository with SHIFT + mouse right button click I open cmd.exe at same folder and give to it command node generate-custom-source-map.js presented below & run (shoot enter):



`````
node generate-custom-source-map.js

`````

<img width="665" height="131" alt="image" src="https://github.com/user-attachments/assets/60248025-4774-49d1-9f38-47d3ec54eab9" />


after a second I get message:  "Custom source map generated successfully."


generated file was in locall folder of repository.

thanks to [mzbac](https://github.com/mzbac) for repo-fork!


[barionleg](https://github.com/barionleg/)

___
___

https://barionleg.github.io/basic-source-map-generator/

# Basic Source Map Generator

A simple, custom-built Source Map Generator for educational purposes. This implementation is basic and has limited functionality compared to the `source-map` npm package. Please note that this example should not be used in production environments.

## Features

- Generate source maps for minified JavaScript files
- Add mappings between the generated and original code
- Add sources and their content to the source map
- Output source maps in the standard JSON format

## Usage

1. Create a basic JavaScript file, `app.js`, and its minified version, `app.min.js`, in your project folder.

2. Use the `CustomSourceMapGenerator` in `generate-custom-source-map.js` to generate a source map for your minified JavaScript file:

```javascript
const fs = require("fs");
const CustomSourceMapGenerator = require("./custom-source-map-generator");

// Read the content of the minified JavaScript file
const minifiedJsContent = fs.readFileSync("./app.min.js", "utf-8");

// Initialize the custom source map generator
const customSourceMapGenerator = new CustomSourceMapGenerator("app.min.js");

// Loop through each line of the minified JavaScript file
minifiedJsContent.split("\n").forEach((line, lineIndex) => {
  customSourceMapGenerator.addMapping({
    generated: { line: lineIndex + 1, column: 0 },
    original: { line: lineIndex + 1, column: 0 },
  });
});

// Add the original source file and its content
customSourceMapGenerator.addSource(
  "app.js",
  fs.readFileSync("./app.js", "utf-8")
);

// Generate the source map
const customSourceMap = customSourceMapGenerator.generate();

// Save the source map as an external file
fs.writeFileSync("./app.min.js.map", customSourceMap, "utf-8");

console.log("Custom source map generated successfully.");
```

3. Run the generate-custom-source-map.js script:

```
node generate-custom-source-map.js
```

This will generate an external source map file named app.min.js.map. To use this source map in your project, add the following line at the end of your minified JavaScript file:

```
//# sourceMappingURL=app.min.js.map
```

## Running the example

1. In the terminal, run the following command:

```
npx http-server .
```

This will start a web server on a default port (usually 8080).

2. Open your browser and navigate to <http://localhost:8080> to view the index.html file.

3. Open the browser's developer tools (usually by pressing F12 or Cmd+Option+I on Mac) to inspect and debug the original source code using the source map.
