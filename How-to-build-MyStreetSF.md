MyStreetSF is a Javascript "Single Page Application" or SPA, written using Node.js and a bunch of helper libraries. Follow these instructions to build your own local copy of the site. After you have your own local copy built and working, you can make your own modifications to the code.

You will need to be comfortable at the terminal / command line to follow these instructions. If you aren't, find a friendly neighborhood web developer to help you out!

Note that the site queries the SFCTA geodatabase for all of its data: every project, including the map layers and all of the project details, are fetched from the geodatabase api. The database is currently available at https://api.sfcta.org/api

# Getting and building the code

1. Install Node.js from https://nodejs.org -- use the latest release of Node version 8.
2. If you don't already have Git installed, install git from https://git-scm.com/downloads
3. Clone this repository: 
   ```bash
   git clone https://github.com/sfcta/MyStreetSF-2.0.git
   ```
4. Download all the required Node packages. This step takes several minutes:
    ```bash
    cd MyStreetSF-2.0.git
    npm install
    ```

5. You now have everything you need to run a local copy of the site. Test it by running the following command:
    ```bash
    npm run dev
    ```

Wait for it to finish compiling, about a minute or so. Then browse to http://localhost:8080 -- voilá!


# 
