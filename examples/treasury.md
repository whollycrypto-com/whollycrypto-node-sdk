# Treasury and address book

Merchant **9.4.4** adds [transfer preparation](https://www.whollycrypto.com/api/#prepare-transfer), [automatic sweeps](https://www.whollycrypto.com/api/#list-sweeps) and the [address book](https://www.whollycrypto.com/api/#list-addresses). Keep credentials outside source code. Each new permission starts off in Settings → API access → Treasury and address book.

## Check access and preview fees

Use `getCapabilities` to check permissions. `treasury_read` allows reading transfers and sweep settings for assigned projects. `address_book_read` covers the merchant's entire address book. Grant `address_book_manage` only if you need to change contacts or request balance checks.

This example assumes a configured client with both read grants and `treasury_prepare`. Use a wallet and asset from the project's sweep list and verify the destination network independently. The amount is a string in atomic units. For a token with six decimals, 25000000 means 25 tokens. Persist the request key before queuing the preview.

```typescript
const access = await client.getCapabilities();
const assets = await client.listSweeps(projectId);
const addresses = await client.listAddresses({chain: "ethereum"});
const preview = await client.prepareTransfer(projectId, {
  transfer: {
    wallet_id: walletId, asset_id: assetId, destination_address: verifiedAddress,
    action: "send", amount_atomic: "25000000", fee_tier: "medium", dry_run: true
  }
}, persistedRequestKey);
const id = preview.data.transfer_id;
if (typeof id !== "string") throw new Error("Missing transfer ID");
const progress = await client.getTransfer(projectId, id);
```

## Approval and progress

Poll `getTransfer` with the returned transfer UUID. Previews cannot be approved. A live plan requires a separate preparation with `dry_run` set to false and a new request key. Review the amount, destination, network, fee limit, gas funding and expiry. Never feed an unread quote straight into approval.

Only `treasury_approve` authorizes `approveTransfer`. Supply the reviewed quote's `plan_hash` as `expected_plan_hash`, its `approval_challenge`, explicit `confirm` set to true and a fresh persistent idempotency key. A 202 response means queued. Follow `transferActivity` and `getActivityIntent` to confirm execution. Use `cancelTransfer` for unsigned work. Blockchain transfers are irreversible.

Retry an interrupted action with the same credential, key and payload. After a timeout check the original transfer before taking another action.

## Automatic sweeps and saved addresses

Use `getSweep` before `saveSweep` and `getAddress` before `updateAddress` or `deleteAddress`. Pass the exact quoted `etag` from the detail response. On 412 reload and review the current settings. Use `checkSweepGas` to preview gas without sending funds.

**Enabling an automatic sweep can spend funds immediately.** Grant `treasury_sweeps` only to a trusted service. Saving an address never authorizes or redirects an existing transfer.
