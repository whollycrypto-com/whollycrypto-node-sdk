# Merchant workspace

Use a merchant client on a trusted device or server with Wholly Crypto 9.4.3 or later. Never ship a shared secret in an app. A user can connect with their API URL and key and keep a nickname locally. MCP can stay off.

Call `getCapabilities` and `listProjects` first. Read `data` and increase `offset` by `limit` while `pagination.has_more` is true. Do this for `listStores` per project too. An empty list is valid. Use the UUIDs from these lists, including for paused records.

## Example

Assume a configured client, a selected project UUID and an editable form. Read the selected project's `data.permissions.manage_workspace` before offering an edit. Capture the ETag immediately on a dedicated client when opening the form. The save step uses the original tag, the approved name and your user's confirmation.

```typescript
const capabilities = await client.getCapabilities();
const firstPage = await client.listProjects({limit: 100});
const stores = await client.listStores(projectId);

const project = await client.getProject(projectId);
const tag = client.lastResponse?.header('etag');
if (!tag) throw new Error('Reload the project before saving.');
// Keep the original tag with the form. Only run this after explicit approval.
if (approved && project.data.permissions.manage_workspace) {
  await client.updateProject(projectId, {name: newName}, {ifMatch: tag});
}
```

On HTTP 412 reload and review the new settings before saving again. Keep each ETag, including quotes, with its own project, store or payment asset selection. Enabling **Workspace administration** on a read/write key allows `createProject`, `createStore`, `updateProject`, `updateStore`, `cancelInvoice` and `resendDelivery`. Use the same idempotency key and identical request on retries of creates, cancellation and resend. Cancelling never refunds funds.

## Sales and delivery tracking

Use `getOverview` with `from` inclusive and `to` exclusive in RFC 3339, an IANA `timezone` and a `basis` of `created_at` or `settled_at`. Keep decimal strings per currency. The invoice value and received assets can differ.

Start `listProjectPayments` with `cursor=0`. Apply rows in ascending `change_cursor` order, updating by `payment_id`, reversing prior contributions when `counts_towards_received` becomes false. Commit each page before storing `next_cursor` per project and filter set. See the [API reference](https://www.whollycrypto.com/api/#list-projects).

Use `listDeliveries` with `status=failed` to investigate callbacks. Correct the receiver before requesting a resend. A queued retry preserves the event ID. Check the new delivery ID for the HTTP result.
