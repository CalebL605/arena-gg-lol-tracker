# Migration from Drexel GitLab

- **Original project:** https://gitlab.cci.drexel.edu/ci10x-2023/group08
- **Original branch:** `main`
- **Source revision:** `8583c96da023f293d395260b6e1dc5c2b8bdaa12`
- **Source revision date:** March 6, 2024
- **Portfolio migration:** December 10, 2026
- **GitHub destination:** https://github.com/CalebL605/arena-gg-lol-tracker

## What was migrated

The source archive supplied the React application, Express proxy, static assets,
and npm manifests/lockfiles. Bundled `node_modules` folders were omitted: use
`npm ci` in the root and frontend directories to restore dependencies.

This is a **source snapshot**, not a transfer of GitLab's Git history, issue
tracker, merge requests, wiki, or access controls. The GitLab page showed 116
commits and four branches; those remain at the original project. The original
GitLab project was not deleted or modified.

## Migration changes

1. Added the root README and this migration record.
2. Added `.gitignore` and `.env.example`.
3. Removed the embedded Riot developer key from `proxyServer.js`, replaced it
   with `RIOT_API_KEY`, and added a missing-key startup check. The previous key
   is not included in this public snapshot. Its owner should rotate/revoke it
   if it is still usable.

The original application behavior and known prototype limitations are otherwise
retained. The team's original attribution is preserved in the About page and
root README; migration does not imply sole authorship by the GitHub account.
