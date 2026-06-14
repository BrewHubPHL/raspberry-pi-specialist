# Next.js LAN Integration

**Impact:** HIGH  
**Tags:** nextjs, hooks, cors, client

## Env

```
NEXT_PUBLIC_PI_SCALE_URL=http://shop-pi.local:5001
NEXT_PUBLIC_PI_TOKEN=<same as PI_SHARED_SECRET>
```

Public env is intentional — secret is **shop-LAN scoped**, not internet-exposed.

## Client hook pattern

```typescript
// Poll /weight every ~800ms while modal open
const res = await fetch(`${PI_SCALE_URL}/weight`, {
  headers: { 'X-Pi-Auth': PI_TOKEN },
});
const data = await res.json();
// Use data.stable before auto-filling shipping weight
```

## Rules

| Rule | Why |
|------|-----|
| Never use Pi weight as final charge weight without server verify | Edge input untrusted |
| Stop polling when modal closes | Reduce Pi load |
| Handle `disconnected` / `fault` statuses in UI | HID unplug happens |
| Capacitor iPad uses same hook | Shop WiFi LAN |

## Server path

Optional Next.js Route Handler can proxy Pi for non-browser clients — still attach auth header server-side.

Hand off checkout math to API Worker — `nextjs-specialist` zero-trust rules.

## References

- `nextjs-specialist` — client env vars
- `capacitor-mobile-specialist` — kiosk on shop iPad
