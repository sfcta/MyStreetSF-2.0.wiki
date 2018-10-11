Note that Chien, Joe, Bhargava have access to the passwords and credentials needed to get into these systems. Nothing is here on Github, sorry 😛 

---

## Portal data --> API server

All project data, with the exception of image thumbnails, comes directly from the Portal. The existing SFCTA geodatabase server fetches the most recent Portal data at regular intervals, and if that fetch is successful, then updates the API database with that latest data. 

During development, there were many hiccups between the two systems, so hopefully these notes will help future debugging of any problems.

- Copies of the fetch scripts are located in `scripts/fetch-portal-data.sh` and `scripts/import-portal-data.sql`. Note that these are NOT the actual scripts which are run! The actual copies are located on the API server, so any changes you make to the Github versions must be manually copied to the API server.
   - `fetch-portal-data.sh` requests a CSV copy of the portal data from portal.sfcta.org
   - `import-portal-data.sql` attempts to convert and import that CSV data into the Postgres database. If it fails, it is not *supposed to* delete the entire database. But sometimes that happened. 😭 

- If you make any changes to either of those two scripts, you must copy them to the API server for them to take effect, e.g:
   - `scp fetch-portal-data.sh administrator@api.sfcta.org:`   *--that trailing colon is mandatory!*

## Geoserver/API Server

The SFCTA geoserver is used for more than just this project. Be extremely careful with any and all changes to its configuration.

All data for this project is located in the `mystreet_sf` namespace. There should be no reason to muck with that. If you want to make changes to the table structure, my recommendation is that you make those changes **in the portal** instead, and then modify `scripts/import-portal-data.sql` accordingly. 

## Web hosting

We are using Github for free web hosting. The MyStreetSF-2.0 repository (which you are currently in) includes a `docs/` folder, the contents of which Github publishes to https://mystreetsf.sfcta.org. 

- Github hosting settings are at [Project Settings](https://github.com/sfcta/MyStreetSF-2.0/settings), just scroll down to **Github Pages**
- Chien set up a `CNAME` DNS record which points the subdomain mystreetsf.sfcta.org to GitHub, following these instructions from Github: [Setting up a custom subdomain](https://help.github.com/articles/setting-up-a-custom-subdomain/)
- **By default, changes in the `/docs' folder do not get pushed to live!** I set this up on purpose so that you can modify the code, test your changes out locally, and even push those code changes to Github, without affecting the live site. To **actually push changes** to the live site, you must run the following commands:
   ```bash
   cd ~/MyStreetSF-2.0
   npm run build
   git add .
   git add --force docs
   git commit -m "my commit message -- pushing to live!"
   git push
   ```

Note that for development, we used [Surge](https://surge.sh) instead of Github because it is easy and free. But Surge asks for money for https: on a subdomain, so we are doing the live hosting on Github.






