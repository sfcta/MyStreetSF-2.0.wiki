Note that Chien, Joe, Bhargava have access to the passwords and credentials needed to get into these systems. Nothing is here on Github, sorry 😛 

---

## Portal data --> API server

All project data, with the exception of image thumbnails, comes directly from the Portal. The existing SFCTA geodatabase server fetches the most recent Portal data at regular intervals, and if that fetch is successful, then updates the API database with that latest data. 

During development, there were many hiccups between the two systems, so hopefully these notes will help future debugging of any problems.

- Copies of the fetch scripts are located in `scripts/fetch-portal-data.sh` and `scripts/import-portal-data.sql`. Note that these are NOT the actual scripts which are run! The actual copies are located on the API server, so any changes you make to the Github versions must be manually copied to the API server.
   - `fetch-portal-data.sh` requests a CSV copy of the portal data from portal.sfcta.org
   - `import-portal-data.sql` attempts to convert and import that CSV data into the Postgres database. If it fails, it is not *supposed to* delete the entire database. But sometimes that happened. 😭 

- If you make any changes to either of those two scripts, you must copy them to the API server for them to take effect, e.g:
   - `scp fetch-portal-data.sh administrator@api.sfcta.org:`

## Geoserver/API Server

The SFCTA geoserver is used for more than just this project. Be extremely careful with any and all changes to its configuration.

All data for this project is located in the `mystreet_sf` namespace. There should be no reason to muck with that. If you want to make changes to the table structure, my recommendation is that you make those changes **in the portal** instead, and then modify `scripts/import-portal-data.sql` instead. 






