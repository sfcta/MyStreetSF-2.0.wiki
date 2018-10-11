After you have set up your local development environment, you can make changes to the site. The general cycle is as follows:

- Start a dev server using `npm run dev`, so you can see a local copy of the site at http://localhost:8080
- Use VS Code to make some changes to the code
- Review your changes in the browser, and debug as necessary, until it is perfect
- Commit your changes to Github using `git add ...; git commit ...; git push`
- When you have a fully baked version ready to go live, build the site in production mode. This will do all the magic necessary, and dump all built files into the `docs/` folder.  Normally the `docs/` folder doesn't get added to the repository, hence the `--force docs` below.
   ```bash
   npm run build
   git add --force docs
   git commit -m "push to live"
   git push
   ```
- When Github notices that there are new files in the `docs` folder, it will update the live site automatically. This can take a few minutes.

That's it! Don't break anything!
