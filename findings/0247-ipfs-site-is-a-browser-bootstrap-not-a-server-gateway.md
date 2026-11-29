# 0247 — `/ipfs-site` is a browser bootstrap, not a server gateway

Claim `B-0247`: at core `fb54e431332a030a566099c76fb2558084765422`,
`GET /ipfs-site/{cid}` is an unauthenticated HTML bootstrap. The server checks
only the path's shape, writes the CID and at most one dial multiaddr into browser
globals, and serves a bundled JavaScript client. All UnixFS retrieval and site
rendering happen in the browser through libp2p/bitswap. This route is unchanged
from the commit behind finding 0073; only `oag serve`'s choice of the multiaddr
has since gained the embedded-provider branch.

## Order of behavior

1. The router registers `/ipfs-site/_bundle.js` and `/ipfs-site/{cid}` with a
   comment that they are deliberately unauthenticated, unlike `/ui/*`. Both sit
   inside the router's rate-limit layer, but no bearer-authorization branch is
   shown for them.
2. `bootstrap_page` accepts a non-empty path segment of at most 100 ASCII
   alphanumeric characters. It does not parse the CID, check that this peer
   holds it, or require a graph permission. Anything else gets `400` and a
   short error page.
3. The accepted string is JSON-encoded into `window.__OAG_IPFS_CID__`. The
   state's optional `ipfs_libp2p_ws_multiaddr` is likewise encoded into
   `window.__OAG_IPFS_MULTIADDR__`, or becomes `null`. The JSON escaping and an
   extra `</` replacement keep the values inside the script literal. The page
   includes the vendored bundle and does no IPFS I/O itself.
4. `serve` fills that state field from the operator's configured
   `libp2p_ws_multiaddr` when present; otherwise it takes the first dialable
   multiaddr reported by the pinning provider. With `embedded` mode this can be
   the provider's real bound WebSocket address; disabled and Kubo providers
   report none unless configured. This makes finding 0246's live libp2p identity
   reachable from the public bootstrap page in embedded mode.
5. The bundle source builds a light Helia node composed with libp2p WebSockets,
   bitswap, identify, Kademlia DHT, and ping. It deliberately omits the HTTP
   gateway and delegated-routing services. The browser listens on no address;
   if given a direct multiaddr, it dials that one address with a permissive
   connection gater because the server-specified node may be plain `ws` on a
   local IP.
6. `loadSite` parses the CID, recursively lists the UnixFS directory with
   `ls`/`stat`, fetches every file with `cat`, makes blob URLs for all non-root
   files, parses `index.html`, rewrites only relative `src`/`href` values that
   match a pinned path, and writes the resulting document into the page.

## What is durable, rejected, and left behind

Durable on the server: nothing is written by this request. The only state used
is the already-resolved optional dial multiaddr. Durable in the browser: the
loaded site exists as blobs created from fetched blocks, and the rewritten
document replaces the bootstrap DOM.

Rejected server-side: path segments that are empty, over 100 characters, or
contain anything outside ASCII alphanumerics. Rejected or reported client-side:
a CID that `CID.parse` cannot parse, a failed direct dial, a directory without
`index.html`, and any other `loadSite` error are rendered into the page's root
element. There is no server-side check that the CID is public, pinned here, or
authorized to the caller.

The source comments call the absence of an HTTP gateway structural: the code
is composed without those services rather than merely configuring them off.
The compiled asset is what the route actually serves; the readable `.src.js`
is the checked-in source for that asset. No browser or server was run.

## Evidence

| ID | Basis | Location |
| --- | --- | --- |
| B-0247a | Implemented routes and unauthenticated intent | `crates/oag-api/src/lib.rs:112-116` |
| B-0247b | Implemented CID shape gate and HTML assembly | `crates/oag-api/src/ipfs_site.rs:28-68` |
| B-0247c | Implemented no-server-fetch intent | `crates/oag-api/src/ipfs_site.rs:1-11` |
| B-0247d | Implemented dial address in state | `crates/oag-api/src/state.rs:51-56` |
| B-0247e | Implemented serve-side selection | `crates/oag-cli/src/serve.rs:87-96` |
| B-0247f | Implemented browser client source | `crates/oag-api/assets/ipfs-site-bundle.src.js:30-74`, `123-169`, `189-195` |
| B-0247g | Documented gateway-free intent | `crates/oag-api/assets/ipfs-site-bundle.src.js:1-18`, `82-95` |
| B-0247h | Implemented bundle serving | `crates/oag-api/src/ipfs_site.rs:19-26`, `63` |
| B-0247i | Unchanged since explained commit | `git diff 87f9e8c1c2..fb54e431 -- crates/oag-api/src/ipfs_site.rs crates/oag-api/assets/ipfs-site-bundle.src.js crates/oag-api/assets/ipfs-site-bundle.js` (no output) |

All source locations are at core `fb54e431332a030a566099c76fb2558084765422`.
Verification: source inspection via `git show`, `git grep`, and a scoped diff.
No HTTP request, browser, or IPFS node was started.

## Change since the previously explained commit

`ipfs_site.rs` and both bundle assets are byte-identical between
`87f9e8c1c2bc8cbfbec1c34800fbf40b2fdae6fe` and
`fb54e431332a030a566099c76fb2558084765422`; finding 0073's disclosure boundary
still holds. `serve.rs` gained seven changed lines in that range; the relevant
new branch at lines 87-96 chooses the embedded provider's bound address when no
operator override is configured. That changes what the unchanged page may
disclose, not how it validates or renders the path.

## Next investigation

Trace `oag_api::transfer::fetch_with_receipt` at the current head: how the
signature-authenticated unauthenticated route selects its local IPFS provider,
what the receipt binds, and which failures write no graph state.
