# The Invitation

A small, traditional event-card style invitation site for GitHub Pages. Guests can RSVP directly to the host over a WebRTC data connection powered by PeerJS.

## Publish with GitHub Pages

In the repository settings, open **Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save. GitHub Pages will publish `index.html`.

## How the peer-to-peer invitations work

1. The host drafts an invitation and shares the generated link.
2. The guest opens the link, reviews the details, and sends an RSVP.
3. PeerJS uses its public signaling service to establish a direct WebRTC data connection between the browsers. The RSVP itself is sent directly between the guest and host; it is not stored by this site.
4. Keep the host's invitation page open while guests reply. Replies are not persisted, so refreshes or closing the page clear the received RSVPs.

The page loads PeerJS from unpkg.com and relies on the PeerJS cloud signaling service, so an internet connection is required. GitHub Pages hosting must be enabled separately in repository settings.
