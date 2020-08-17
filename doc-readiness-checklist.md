# Doc readiness checklist

- [x] Complete basic site configuration
   - [ ] Archive the PDF of the previous version from the `master` branch. Rename it to `Zowe_Documentation_x.y.z.pdf`.

   - [x] Required for Major and Minor releases: Archive the `master` branch (See [instructions](https://github.com/zowe/docs-site/wiki/How-to#archive-document-and-create-a-version))
      
      Ensure that the build is successful. Otherwise, there will be many broken links when the staging branch is updated. For patch releases (third digit update), 

   - [x] Bump the release version in the `docs-staging` branch

      Search and update the release version number in the documentation where appropriate. Usually the following files need to be updated: 

      - `docs-site/docs/.vuepress/config.js` (TOC and navigation): Update the `const CURRENT_ZOWE_VERSION = 'x.x.x'`row and the `description: 'Version x.x.x LTS'` row.
      - `docs-site/docs/README.md` (homepage): Update the version and the PDF download links. 
      - `docs-site/docs/.vuepress/versions.json` (drop-down menu): Update the URI to the previous version. Add the new version at the beginning.
  
   - [x] Update Algolia search (See [instructions](https://github.com/algolia/docsearch-configs/blob/master/configs/zowe.json#L7))

- [ ] Update BoM (manual, ask in the [#zowe-build](https://openmainframeproject.slack.com/archives/CC9QW5NJE) channel) 
- [ ] When final RC is ready: Run TPSRs (See [Instructions](https://github.com/zowe/docs-site/wiki/How-to#how-to-prepare-appendix-for-a-new-release))
- [ ] Run release notes process 
   - [x] Immediately after the previous release is published: Update the release notes file `summary-of-changes.md` to add a placeholder section for the upcoming release (should include three sections: notable changes, new features and enhancements, bug fixes).
   - [ ] Inform squad writers to review the individual CHANGELOGs
   - [ ] Email and Slack to ask all squad leads and the community to provide notable changes entry
   - [ ] Pull CHANGELOGs content for the latest release to the release notes document 
   - [ ] Email and Slack to ask all squad leads to review the first release notes draft
   - [ ] Email and Slack to ask all squad leads to confirm the final draft 
- [ ] 2-3 days before the release date: Create PR to merge `docs-staging` to `master` to get ready for publish (PR state should be green)
  - Fix all broken links 
  - For DCO failure, bypass DCO and inform relevant submitters to update the `DCO_signoffs` folder. 
  - Inform build squad (Steve, Robbie) of the PR