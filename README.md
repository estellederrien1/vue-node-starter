# My Vue.js + Node.js + MongoDb Atlas Full stack starter ! 
- 极速的 2020 版现代 Vue.js + Node.js 应用启动模板。
- 支持多种语言：中文、印地语、法语、英语、德语、西班牙语、日语、俄语、阿拉伯语等。
- 后端 CRUD（增、删、改、查）文件结构直观易懂，风格类似于 PHP 或 Java 项目。
- 厌倦了编写重复的 CRUD 代码？直接调用 `generic_crud.js` 即可！
- 图片存储于 Cloudinary，文件则通过 FTP 存储。
- 内置基于 Mocha 和 Chai 的 Vue.js 组件单元测试。
- 该模板适用于 JavaScript 数据科学项目，涵盖线性回归、神经网络、K-means 聚类等应用场景。
- Git 提交可自动同步至 Heroku。
- 支持切换使用 https://www.creative-tim.com/templates/vuejs?page=1 提供的模板。
- 采用基于会话（Session）的身份验证机制（不使用 JWT 令牌）。


## Demos
<b>HEROKU LIVE DEMO </b>->  : https://vuestartergit.herokuapp.com/  

<a href="https://heroku.com/deploy">
  <img  align="right"  src="https://www.herokucdn.com/deploy/button.svg" alt="Deploy">
</a>

![ScreenShot](screenshot-3.png)

## Desc
This 2020 starter aims is to be able to start any web-app, with all ready generics components, the starter is plugged to a node.js + mongoDb Atlas back end . <br><br>


## LATEST STARTER NEWS ! 
  <br>
  03-21-2022: Warning, this starter now has heroku server global variables, so a simple clone will maybe fail, you'll have to refill config.json<br>
  31-10-2020 :  Nice Node-Mysql routes and cruds generator : https://github.com/o1lab/xmysql : I will do another vue-node-mysql starter only using <b>xmysql</b> real fast, it is great and so impressive, <b>no need to write routes or cruds files no more in a relational env </b> I can't believe my eyes!. Also this is also nice : https://github.com/johnroers/dbCRUD <br>
  30-10-2020 : All of theses queries are very important : https://docs.mongodb.com/manual/reference/operator/aggregation-pipeline/ , for example, $geoNear query is really cool<br>
  26-10-2020 : Refactoring groups crud using mongoose populate joints<br>
  25-10-2020 : Nice documents : JWT auth vs Sessions auth : https://medium.com/@sherryhsu/session-vs-token-based-authentication-11a6c5ac45e4<br>
  19-10-2020 : Currently converting the standard node cruds to a reusable generic node CRUD <b>generic_crud.js</b>: 10 * fasters dev comin soon ... All mongoose schemas will be centralized in <b>models.js</b> !<br>
  19-10-2020 : Another Generic CRUD doc : https://medium.com/@bvodola/crud-routes-generator-with-node-express-js-mongoose-30a16538e16a<br>
  18-10-2020 : The users Filters "localstorage memory" must be stored in the centralized VUEX store, App logs have to be centralized in the middleware.js file<br>
  10-10-2020: A Nice generic backend Controller there : https://github.com/DavideViolante/Angular-Full-Stack/blob/master/server/controllers/base.ts<br>
  10-10-2020 : Ftp files are now downloadable from public  users profiles - Coming soon : Social networking on each publics profiles,  infinite scrolls, mooving duplicated AXIOS functions to VUEX<br>
  05-10-2020 :Currently installing Mongoose , and refactoring all cruds files.<br>
  05-10-2020 : Very nice article : https://developer.mongodb.com/article/mongoose-versus-nodejs-driver<br>
  02-10-2020 : Finally, Mongoose is needed, because the datas models aren't well described <br>
  01-10-2020 : Added VueX , When a user logs in, his JSON object is now stored in the VUEX store (main.js).<br>
  09-26-2020 : next dev step is resolving the user front end storing problem(Actually both stored as global $user for navbar displaying and in localstorage, this duplicate is bad), I will probably install Vuex<br>
  09-26-2020 : Trying to get new ideas from this starter : https://github.com/christopherliedtke/vueX_nodeExpress_mongoDB_wAuth_starter<br>
  09-26-2020 : Users Filters are now localstorage stored .<br>
  09-26-2020 : an app logStream is now installed.<br>
  09-19-2020 : The app is now blazin' fast ! We can moove forward now !!<br>
  09-19-2020 : The group query was slowing the readUsers web service a lot ! Disabled and making it a background task theses days! ReadUsers is now immediate ! The app will be blazin' fast<br>
  09-10-2020 : The infinity free FTP policy is limiting and blocking at a certain point :  230-Your bandwidth usage is restricted... I am currently searching for another FTP - reading and downloading from FTP is now working<br>
   09-17-2020 : Uploading multiples files to the FTP server is now working, next step is reading files from FTP ...<br>
  08-05-2020 : Uploadings pics is now active on heroku, switching to the tmp directory. next step is activating the ftp files uploading<br>
  08-04-2020 : I'm currently focused on performance issues ( initial loading is too slow)<br>
 08-04-2020 : This app is now automatically synced to heroku, when commiting, its so easy to use !<br>
 08-04-2020 : Pictures are now stored on cloudinary, i'm trying to use the lazy loading module<br>
 08-04-2020 : I'm on  files uploading code refactoring , untill its finished, uploading wont work.<br>

 

<br />

![ScreenShot](screenshot-4.png)

## What's in files ?
-   <b>CONFIG.JSON</b> This is the app configuration , db connexion, ftp connexion, choosing dev or prod, etc ...<br>
-   <b>SERVER.js</b> This is the node.js server: Includes the node.js params, node session module loading and the MIDDLEWARE and CRUDS web services loading. <br>
-   <b>\SRC</b> : This is where you develop the front end vue.js application, this is basically the complete VUE.JS FRONT END application. <br>
-   <b>\DIST</b> : This is where the built appears when you type NPM RUN BUILD, This is the final front end vue.js app ready for production.<br>
-   <b>\MODELS</b> : Model your Json objects using MonGoose in this directory  <br>
-   <b>\CRUDS</b> : Each file is a CRUD WEBS SERVICES( create , read, update , delete).<br>
-   <b>\APPSYSTEM</b> : There, you can find the MongoDb ATLAS Authentication web service (auth.js), and the middleware functions used for webs services middleware control (middleware.js)<br>
-   <b>\TMP</b> : This is a mandatory directory , used for Heroku files uploads.  <br><br>
-   <b>\SRC\App.vue</b> : There, you can find the global medias queries CSS styles, making the app fully responsive on all medias, this is an important part ! . </b>





## Features:
- VUEX data store<br />
- Users CRUD<br />
- MongoDb atlas Auth system<br />
- Middleware file dedicated to the web services (middleware.js)<br />
- Mongoose schema modeler and POPULATE features Json Objects joints<br />
- Permissions and Role store <br />
- FTP Files management <br />
- Dashboard with some graphicals libs (Apex charts)<br />
- Form validator : (https://vuelidate.js.org/#getting-started)<br />
- Internal Messenger system<br />
- Calendar lib<br />
- V-dialog lib<br />
- Notifier https://github.com/euvl/vue-notification<br />
- multi selector : https://vue-multiselect.js.org/ <br />
- vue-range-slider : https://github.com/xwpongithub/vue-range-slider<br />
- logStream file for connexions logs, actions logs, etc ...<br />



![ScreenShot](screenshot-2.png)

<br /><br />
## Data science  ...<br />
- Linear solver lib : https://www.npmjs.com/package/javascript-lp-solver and/or https://github.com/jvail/glpk.js<br />
- Linear multiple regression lib : https://github.com/luccastera/shaman<br />
- Neural network  : https://github.com/BrainJS/brain.js<br />
- Probability distribution lib : https://www.npmjs.com/package/probability-distributions<br />
- Kmeans lib : https://www.npmjs.com/package/node-kmeans<br />
- Random forest lib : https://github.com/mljs/random-forest<br />
- AJAX call some to some python matplot scripts - pictures generators from a FLASK server.<br />
<br /><br />


## Project setup
```
npm install
```
Clone the depot using smargit, then install the node modules at the root of the app<br>

Create a mongoDbAtlas account, Create a cloudinary account, Create and ftp account, then fill config.json


### Compiles and hot-reloads for development on port 8080

```bash
# Starting the vue.js dev env on port 8080, Axios queries are forwarded to port 80 using vue.config.js
# Open a cmd window on WINDOWS then enter: 
npm run serve 

# Starting the node server on port 80
# Open another CMD window then enter : 
node server.js

```
When you want to develop the vue.js application, run these 2 commands in 2 differents windows CMD, at the root of the app.
<br /> Then, go in your browser to localhost: 8080, and modify the files in the \ SRC directory
<br /> To modify the BACK END, it is rather in the CRUDS directory<br>



### Compiles and minifies for production
```
npm run build
```
When you are satisfied with your development, you generate a BUILD of your vue.js app which is compressed and optimized, it then appears in the \ DIST directory.<br>


### Run build on port 80
```
npm run start
```
To test your BUILD on port 80, just type localhost: 80 in your browser! In fact, there is only one node server running all the time!<br>


### Publishing on HEROKU
It is so simple and automatic, 1. Clone this depot in your github, 2. Simply go to heroku and go to the deploy tab then manually deploy your app. 3. Don't even sync the \dist directory when commiting, Heroku does it for you !<br>



### Run your unit tests
```
npm run test:unit
```

### Lints and fixes files
```
npm run lint
```

### Customize configuration
See [Configuration Reference](https://cli.vuejs.org/config/).


## Let's have a look at a Mongoose User Schema, for a better understanding:

```
const UserSchema = new Schema({
    _id: ObjectId,
    prenom: { type: String, required: true },
    nom: { type: String, required: true },
    email: { type: String, required: true },
    password: { type: String, required: true },
    role: String,
    permissions: Array,
    filenames: Array,
    groups: Array,
    last_update: String,
    img: String,
    birthday: String,
    age: String,
    job: String,
    mentra: String
});
```

<a href="https://www.openode.io/">Sponsored and hosted by opeNode.io</a>
