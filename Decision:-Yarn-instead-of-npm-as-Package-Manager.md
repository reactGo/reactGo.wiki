# Why Yarn

## Deterministic 
   - every `yarn install` results in the exact same file structure in `node_modules` across all machines.
   - This was the deciding factor for me. Determinism is important in projects. Developers no longer have to grapple with shrinkwrap files.

## Fast 
  - Yarn caches every package it downloads & parallelizes operations to maximize resource utilization.

## Further Reading
Other features can be read on the [yarnpkg](https://github.com/yarnpkg/yarn) repository and the introductory [blog post](https://code.facebook.com/posts/1840075619545360)



