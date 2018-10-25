```diff
diff --git a/package.json b/package.json
index 3cf848d..29a3051 100644
--- a/package.json
+++ b/package.json
@@ -17,7 +17,11 @@
     "url": "http://github.com/solana-labs/solana-web3.js.git/issues"
   },
   "publishConfig": {
-    "access": "public"
+    "access": "public",
+    "tag": "dev"
+  },
+  "release": {
+    "branch": "dev"
   },
   "main": "lib/index.cjs.js",
   "module": "lib/index.esm.js",
@@ -41,9 +45,9 @@
     "lint": "eslint .",
     "lint:fix": "npm run lint -- --fix",
     "lint:watch": "watch 'npm run lint:fix' . --wait=1 --ignoreDirectoryPattern=/doc/",
-    "localnet:up": "bin/localnet.sh up",
+    "localnet:up": "bin/localnet.sh up edge",
     "localnet:down": "bin/localnet.sh down",
-    "localnet:update": "bin/localnet.sh update",
+    "localnet:update": "bin/localnet.sh update edge",
     "localnet:logs": "bin/localnet.sh logs -f",
     "ok": "npm run lint && npm run flow && npm run test && npm run doc",
     "prepare": "npm run clean && npm run ok && npm run build",
```
