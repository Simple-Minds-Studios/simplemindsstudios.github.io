# SMS project publication protocol

1. Create the organization repository and publish its standalone Pages site. Leave its custom domain blank.
2. Register the public repository in projects/catalog.json; run scripts/check_public_catalog.py --live.
3. For a canonical-domain route, explicitly check out the project in .github/workflows/pages.yml and copy only reviewed public website files into _site/<slug>/ before artifact upload. Test the index and required assets. Do not copy private archives or unreviewed submissions.
4. Add the reviewed homepage feature or directory link, using a relative canonical route when integrated.
5. Check the canonical repository Actions deployment and verify the custom-domain route, standalone URL, assets and mobile layout. A successful standalone build does not establish canonical routing.
6. Project changes require a fresh canonical deployment to update copied content; dispatch the canonical workflow or commit an approved update. Automatic cross-repository triggering is not implemented.
7. If deployment fails, inspect catalog and build logs; revert the relevant commit if necessary. Do not change DNS or reassign the custom domain for a missing project route.

Examples: The Screening Room and THE OTHER SENSES. The latter initially publishes only index.html and assets; expand the explicit allowlist after artwork review.
