# Backend and frontend integration notes

This file tracks API capabilities that are currently missing or limited and describes the resulting frontend behavior. Update it when the backend API changes.

## Current limitations

1. **Organizer-specific event listing:** there is no dedicated "my events" endpoint, and event responses do not expose the organizer. The organizer page may list upcoming events broadly; server-side ownership checks still determine whether edits are allowed.
2. **Organizer reporting:** event-level sales, revenue, attendee, and booking reports are not implemented.
3. **Payment status retrieval:** after a payment request returns `202` with a processing status, the UI asks the user to refresh bookings rather than polling a payment-status endpoint.
4. **Booking detail retrieval:** there is no dedicated booking detail route; bookings are displayed as cards.
5. **Refresh-token revocation:** sign-out clears the client session, but the backend does not provide refresh-token revocation.
6. **Token storage:** JWTs are returned in JSON. The frontend stores the access token in memory and the refresh token in `sessionStorage`. An HttpOnly, Secure, SameSite cookie-based refresh-token design would reduce exposure to client-side script access, but requires coordinated backend changes.
7. **Event discovery:** event images, categories, server-side search, and date filters are not exposed by the current API. The frontend's page filter only filters the currently loaded page.
8. **Profile updates:** the profile view is read-only because an update endpoint is not available.
9. **Payment provider:** the backend uses a payment simulator and does not integrate a real provider or production email service.
10. **Admin frontend:** Django admin is available separately; the React application does not provide a dedicated admin interface.

## Development rule

Do not hide or fake missing backend capabilities in the UI. When implementing one of these features, add the backend contract, permissions, tests, and frontend behavior together, and update this document when the limitation is resolved.
