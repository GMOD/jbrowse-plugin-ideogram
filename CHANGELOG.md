## [2.0.0](https://github.com/GMOD/jbrowse-plugin-ideogram/compare/v1.2.3...v2.0.0) (2026-08-09)

### Bug Fixes

- Point repository.url at GMOD, which is where the repo now lives ([e71fac4](https://github.com/GMOD/jbrowse-plugin-ideogram/commit/e71fac4f47ceb4a48964f8aaa595420827349c3d))

### Chores

- Publish to npm via trusted publishing ([eb04ee3](https://github.com/GMOD/jbrowse-plugin-ideogram/commit/eb04ee3c178323f6be11cb4b76ff3f497d1ebef7))
- Replace tsdx with esbuild, and modernize the dependency tree ([ff39324](https://github.com/GMOD/jbrowse-plugin-ideogram/commit/ff393244d49738bb045033e154410058ef496eaa))

### Refactoring

- V5 conventions, and drop @mui/x-tree-view for a local tree ([d67e3eb](https://github.com/GMOD/jbrowse-plugin-ideogram/commit/d67e3eb743ce3d5ce7553f31409bde8eb34be4e5))
- Read version from the generated src/version.ts, as gwas does ([b582787](https://github.com/GMOD/jbrowse-plugin-ideogram/commit/b58278765c2a0e364b744fdfcb31c81812e79329))

## [1.2.3](https://github.com/GMOD/jbrowse-plugin-ideogram/compare/v1.2.2...v1.2.3) (2022-05-13)

### Other Changes

- Adding help dialog for annots format ([5c02346](https://github.com/GMOD/jbrowse-plugin-ideogram/commit/5c02346760ccfa256b883af990f5c7460204c248))
- Changing link to reactome ([6f60f92](https://github.com/GMOD/jbrowse-plugin-ideogram/commit/6f60f92b4600fa9cc4f1335c023f594792efd218))
- Enhancement to make annotations persistent per session ([34de5b6](https://github.com/GMOD/jbrowse-plugin-ideogram/commit/34de5b6951c3ec59fbc344672b40a5b07131be3d))
- Remove console log ([8c35882](https://github.com/GMOD/jbrowse-plugin-ideogram/commit/8c35882d39fd1566c4719b68591b7a46b72833fe))
- Ensure analysis results arent duplicated on refresh ([c2601b6](https://github.com/GMOD/jbrowse-plugin-ideogram/commit/c2601b652057ca89d914ec54f7c6790b14719faf))

## [1.2.2](https://github.com/GMOD/jbrowse-plugin-ideogram/compare/v1.2.1...v1.2.2) (2022-02-22)

### Other Changes

- Sync w reactome plugin ([8fd16d0](https://github.com/GMOD/jbrowse-plugin-ideogram/commit/8fd16d0aa4945429aafdfb4e74d880cc59a47de3))

# v1.2.1

- updated annotated widget information to have hierarchy of pathway information
- updated synchronization between reactome pathway table and its coordinating ideogram view
- updated UI to guide user action better based on their workflow

# v1.2.0

- added ability to enhance annotations with reactome pathway data
- added reactome pathway annotations in ideogram widget for individual genes provided
- added reactome pathway annotations for full file in a separate view for the list of genes provided
- added highlight when clicking on an annotation
- added highlight when clicking on a pathway in the separate view to highlight features in that pathway
- added cross-reference remote file for genome locations if location data is not provided

# v1.1.0

- Moved File > Add > Ideogram View to Add > Ideogram View
- Applied default view title to view
- Added View Menu toggles for sex and (figure) orientation
- Added configuration menu before opening the view for assembly and region
- Added ability to view single region of ideogram as well as all regions
- Added View Menu toggle for 'Show all Regions' and 'Return to import'
- Added FileSelector to accept annotation files
- Added an 'adapter' to process TSV files for annotations (note: to annotate this file needs to have certain features, see the README for details)
- Added IdeogramFeatureWidget to display annotation data that has been clicked
- Added ability to view or hide annotations that have been uploaded to the ideogram

# v1.0.0

- Initial bare bones release using ideogram.js
