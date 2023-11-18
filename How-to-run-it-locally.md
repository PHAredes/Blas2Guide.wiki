## Prerequisites

You can find them [here](https://vitepress.dev/guide/getting-started#prerequisites).
Note you will also need to have [Git](https://git-scm.com/) installed to clone the repo.

**TL;DR**:
- [Node.js](https://nodejs.org/en) 18 or higher;
- Terminal emulator;
- [VSCode](https://code.visualstudio.com/) is recommended, with [Vue.js](https://marketplace.visualstudio.com/items?itemName=Vue.volar) extension..

## Installing and running

Fork the project (if you are going to add content to the guide fork the branch 'content') and clone your on fork to your desktop

To install, open the project main folder on terminal and run:

```bash
npm install
```

Then to start developing you can run:

```bash
npm run dev
```

It will run the server by default at http://localhost:5173/. If the port is busy it will just run on another port sequentially and show you on terminal

![Captura de tela 2023-11-17 231009](https://github.com/PHAredes/Blas2-Speedrun-Guide/assets/102255259/2bebe772-d26e-4c62-a328-9da042d477cb)

Now you can just open it on your default browser and start coding

## Tips

- In the development mode (which is really fast to run the server and update content) you don't need to restart the server if you made some mistake;
- Content is updated automatically when you save the file, so you also don't need to reload the page even if you broke the file, just fix it and save
and page content will be updated.
- Vitepress can run on dev mode no matter how broken your links are.
- Vitepress will throw an AOT exception if you try to built the project with broken links; so, to check if your links are fine, you can:
 - run _npm run build_;
 - look at the logs displayed on terminal, they will show exactly where are the broken links; you can just click to be sent to the broken link location and fix them