# Background-Remove-On-Edge

Remove image backgrounds directly in the browser using `briaai/RMBG-1.4` with WebGPU-first and WASM fallback.

## Features
- Upload image
- Remove background (client-side only, no inference backend)
- Download transparent PNG
- Quality mode:
  - `Balanced`: downscale very large images for speed/stability
  - `Max quality`: keep original resolution

## Stack
- Vite + Vanilla JavaScript
- `@huggingface/transformers`
- Unit tests: Vitest
- E2E tests: Playwright
- CI: GitHub Actions

## Local setup
```bash
npm install
npm run dev
```

## Scripts
- `npm run dev`: start local dev server
- `npm run build`: production build
- `npm run preview`: preview production build
- `npm run test:unit`: run Vitest unit tests
- `npm run test:e2e`: run Playwright e2e tests (mock inference mode for deterministic CI)
- `npm run test:smoke-real`: run optional real-model smoke test (downloads model assets)

## Notes
- E2E defaults to `VITE_E2E_MOCK_INFERENCE=1` so tests do not download model weights in CI.
- Real smoke test uses `playwright.real.config.cjs` and real RMBG model inference in browser.
- Model license tag currently reports `license:other`; perform license review before production deployment.

## Publish automatically to Ixion

The `deploy-ixion` workflow publishes to
`https://sarahklug.com/background-remover/` on pushes to `main`.

1. In local PowerShell, generate a fresh key for GitHub Actions. Choose an empty
   passphrase when prompted. Keep your existing root SSH key for your own login.

   ```powershell
   ssh-keygen -t ed25519 -f "$env:USERPROFILE/.ssh/ixion-background-deploy"
   Get-Content "$env:USERPROFILE/.ssh/ixion-background-deploy.pub"
   ```

2. On Ixion, log in as root. If `command -v rsync` prints nothing, install
   `rsync` with the server's package manager. Create the deploy account and app
   directory. Replace the quoted placeholder with the full public key from step 1.

   ```bash
   useradd --create-home --shell /bin/bash background-deploy
   install -d -m 700 -o background-deploy -g background-deploy /home/background-deploy/.ssh
   printf '%s\n' 'restrict PASTE_PUBLIC_KEY_HERE' > /home/background-deploy/.ssh/authorized_keys
   chown background-deploy:background-deploy /home/background-deploy/.ssh/authorized_keys
   chmod 600 /home/background-deploy/.ssh/authorized_keys
   install -d -m 755 -o background-deploy -g background-deploy /var/www/sarahklug.com/background-remover
   awk '{print "95.179.245.130", $1, $2}' /etc/ssh/ssh_host_ed25519_key.pub
   ```

3. In the GitHub repo, open **Settings > Secrets and variables > Actions** and
   add two repository secrets. Set `IXION_DEPLOY_KEY` to the contents of the new
   private key file (without the `.pub` extension). Set `IXION_KNOWN_HOSTS` to the
   single line printed by the last command on Ixion.
4. Commit and push the workflow and app changes to `main`. Check
   **Actions > deploy-ixion** and open the site after the job succeeds.

The existing Nginx root and index settings serve the new subdirectory. If you
want the two previous public paths to forward to the new address, add the
following in the HTTPS server block, replacing the old `/BackgroundRemover/`
location block. Run `nginx -t` before reloading Nginx.

```nginx
location ~ ^/(BackgroundRemover|Background-Remove-On-Edge)/?$ {
    return 301 /background-remover/$is_args$args;
}
```
