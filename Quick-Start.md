For start, use `singlighter` to create a new project
```bash
npx singlighter@latest new YOUR_PROJECT_NAME
```
For example
```bash
npx singlighter@latest new blog
```
This command will creating a directory like it
```
blog
├── Scripts
│   ├── Accessors
│   ├── Components
│   ├── Hooks
│   │   └── Fisher.js
│   ├── Pages
│   │   └── HomePage.js
│   ├── App.js
│   ├── Router.js
│   └── Singlight.js
├── Styles
│   └── main.css
├── index.html
├── nginx.conf
├── singlighter
└── .htaccess
```
Now change your directory
```bash
cd blog
```

# Serving App
For serving SinglightJs app, you need to use `node` and singlighter
```bash
node singlighter serve
```
This command will creating a server on your localhost and port 8000

If port 8000 is busy, `singlighter` tries to serve app on port 8001, if port 8001 is busy, tries to serve on port 8002, ...

And you can set a custom port for serving
```bash
node singlighter serve 3000 # App will serving on port 3000
```