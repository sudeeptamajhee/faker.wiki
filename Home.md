# Validate Node version
C:\tmp> node -v<br/>
`v12.14.0`

# Validate npm version
C:\tmp>npm -v<br/>
`6.13.4`

C:\tmp>mkdir faker

C:\tmp>cd faker

# Install json-server Library
C:\tmp\faker>**npm install json-server --save**

`npm WARN deprecated request@2.88.2: request has been deprecated, see https://github.com/request/request/issues/3142`<br/>
`npm WARN saveError ENOENT: no such file or directory, open 'C:\tmp\faker\package.json'`<br/>
`npm notice created a lockfile as package-lock.json. You should commit this file.`<br/>
`npm WARN enoent ENOENT: no such file or directory, open 'C:\tmp\faker\package.json'`<br/>
`npm WARN faker No description`<br/>
`npm WARN faker No repository field.`<br/>
`npm WARN faker No README data`<br/>
`npm WARN faker No license field.`<br/>

`+ json-server@0.16.0`<br/>
`added 228 packages from 124 contributors and audited 449 packages in 15.638s`<br/>

`7 packages are looking for funding`<br/>
  `run `npm fund` for details`<br/>

`found 0 vulnerabilities`<br/>

# Install faker Library
C:\tmp\faker>**npm install faker --save**

`npm WARN saveError ENOENT: no such file or directory, open 'C:\tmp\faker\package.json'`<br/>
`npm WARN enoent ENOENT: no such file or directory, open 'C:\tmp\faker\package.json'`<br/>
`npm WARN faker No description`<br/>
`npm WARN faker No repository field.`<br/>
`npm WARN faker No README data`<br/>
`npm WARN faker No license field.`<br/>

`+ faker@4.1.0`<br/>
`added 1 package from 1 contributor and audited 1558 packages in 3.05s`<br/>

`7 packages are looking for funding`<br/>
  `run `npm fund` for details`<br/>

`found 0 vulnerabilities`<br/>

# Create a generate.js file with below code, which one will execute to generate fake JSON data
`var faker = require('faker');`<br/>
`var fs = require('fs');`<br/>

`var database = { products : [] };`<br/>

`for(var i=1;i<=10;i++){`<br/>
	`database.products.push({`<br/>
		`id: i,`<br/>
		`name: faker.commerce.productName(),`<br/>
	        `description: faker.lorem.sentences(),`<br/>
		`price: faker.commerce.price(),`<br/>
		`imageUrl: "http://source/unsplash.com/100*80/?product",`<br/>
		`quantity: faker.random.number()`<br/>
	`});`<br/>
`}`<br/>

`fs.writeFileSync('database/products.json', JSON.stringify(database));`<br/>

# Execute generate.js to generate fake JSON data
C:\tmp\faker>**node generate.js**

# Run the json-server with port number 3004
C:\tmp\faker>**npx json-server --watch database/products.json --port 3004**

 ` \{^_^}/ hi!`<br/>

  `Loading database/products.json`<br/>
  `Done`<br/>

  `Resources`<br/>
  `http://localhost:3004/products`<br/>

  `Home`<br/>
  `http://localhost:3004`<br/>

  `Type s + enter at any time to create a snapshot of the database`<br/>
  `Watching...`<br/>
