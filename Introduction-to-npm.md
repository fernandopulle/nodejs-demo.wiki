NPM is a package manager software for Node.js currently owned by Github. 

package.json : Keep package information of the project <br/>
package-lock.json : Keep package information with the complete details of the dependencies including version number, checksums etc.
***

1. Check installed version
> * npm --version 
> * npm -version 
> * npm -v
2. Check npm locations 
> * npm root 
> * npm root -g 
3. Initialise a project 
> * npm init 
> * npm init -y  &nbsp;&nbsp;&nbsp;&nbsp;  Skip the questions 

 &nbsp; &nbsp; &nbsp; &nbsp; This will generate package.json file 

4. install dependencies
> * npm install  &nbsp; Install dependencies.
> * npm install --save-dev <dependencies> &nbsp;&nbsp; Install development dependencies.
>> * npm -i -D <dependencies>
> * npm install --save <dependencies> &nbsp;&nbsp; Install development dependencies and save in package.json.
> * npm install --save -g <dependencies>  &nbsp;&nbsp; Install dependencies globlally.
>> * npm -i -g <dependencies>
5. remove dependencies 
> * npm remove <dependency> 
> * npm uninstall <dependency>
6. Versioning of dependencies 
> * ~
> * ^

7. NPX   
> - npx cowsay "Hello world"


