# Mixtape MVP Product Brief

## Working Thesis

Mixtape is a direct-to-artist, collectible music gifting platform built around the emotional value of hand-made mixtapes.

The product is not trying to replace Spotify as a utility streaming catalog. It is closer to Bandcamp plus social gifting plus cassette collector culture: users pay to create, customize, send, receive, and collect digital cassette tapes that contain music licensed directly from participating artists.

The core promise is simple:

- Listeners get music objects that feel personal, tactile, permanent, and giftable.
- Artists get paid from purchases, not plays.
- Mixtape creators can become curators with their own following and influence.
- Collections feel physical, owned, and durable rather than rented from a subscription catalog.

## Product Positioning

Mixtape should lead with ownership, gifting, and artist support rather than cheaper streaming.

Spotify and other streaming services are optimized for access, scale, passive listening, and subscription retention. Mixtape should be optimized for intentionality: choosing songs, arranging them, designing an artifact, sending it to someone, and building a visible collection over time.

The better comparison set is:

- Bandcamp: direct artist support and purchased music.
- Physical cassette culture: limited objects, shells, labels, liner notes, wear, editions, and scene identity.
- Social gifting: a mixtape as a message from one person to another.
- Collector apps: shelves, rarity, object history, customization, and completion.

## Target Initial Market

The MVP should target smaller independent artists who are not heavily tied up in label, publisher, or distributor constraints.

Good initial artist profile:

- Self-released or grassroots artists.
- Artists who already sell music, tapes, merch, or downloads directly.
- Artists with small but committed audiences.
- Artists in scenes where physical or collectible music culture already resonates.
- Artists who control their masters and publishing, or whose collaborators can clearly grant permission.

Examples of strong early scenes:

- Indie rock and local scenes.
- Electronic, ambient, experimental, and beat music.
- Punk, hardcore, DIY, and house-show communities.
- Vaporwave, synthwave, cassette revival, and nostalgia-heavy genres.
- Underground hip-hop and bedroom pop.

The MVP should probably be invite-only or manually approved at first. This creates trust, reduces fake uploads, and helps the platform establish a clear taste identity.

## Core User Roles

### Artists

Artists upload tracks or full releases, set pricing/licensing preferences, and receive revenue when their music is purchased directly or included on a paid mixtape.

Artist appeal:

- Higher payout per sale than streaming economics.
- No dependence on per-play royalty pools.
- Ability to monetize small but committed audiences.
- New discovery through curators and gift recipients.
- Stronger emotional framing: fans are buying music objects, not merely streaming tracks.
- Durable catalog value from long-tail sales.

### Mixtape Creators

Creators assemble tracks from the approved Mixtape catalog, customize the cassette object, write notes, and send or publish mixes.

Creator appeal:

- Making a mixtape feels expressive and personal.
- Curators can build identity and influence.
- Featured or famous creators can drive sales for artists.
- Eventually, creators may earn a share when their public mixes sell.

### Listeners and Collectors

Listeners receive mixtapes, play them on web or mobile, and build collections of tapes and playback machines.

Collector appeal:

- A personal cassette shelf instead of a disposable playlist library.
- Custom tape shells, labels, wheels, wear, colors, editions, and notes.
- A sense of permanence: tapes remain in the collection.
- Playback machines such as boomboxes, decks, and hi-fi systems.
- Optional sonic coloration through playback systems.

## Rights and Licensing Approach

The desired model is intentionally simpler than traditional streaming.

Mixtape should avoid per-play payouts. Artists are paid when music is sold directly or included on a paid mixtape. Playback after purchase should not generate additional royalties inside the platform.

### Core License Assumption

Participating artists grant Mixtape a permissive license to sell their uploaded music as part of:

- Direct artist releases.
- User-created mixtapes.
- Gifted tapes.
- Collector library playback.
- Optional personal downloads, if enabled.

For legitimate uploads, the buyer's access should be permanent. The artist should be able to delist future sales, but not remove already-purchased tapes from collector libraries.

This is central to the product promise: buying or receiving a tape should feel like owning a real physical cassette.

### Important Limitation

The no-takebacks promise can only fully apply when the uploader actually controls the rights.

If someone uploads stolen music, uncleared samples, unauthorized cover songs, or music owned by someone else, Mixtape may be legally required to remove or restrict playback. The product should acknowledge this edge case without making it the normal experience.

Recommended policy:

- For valid artist uploads: purchased tapes remain playable permanently.
- For fraudulent uploads: freeze sales and payouts, investigate, remove or restrict if legally required, preserve the cassette artifact where possible, and issue refund/credit to affected buyers.

### Artist Warranty

Each artist should explicitly confirm that they control or have permission for:

- The master recording.
- The composition/publishing rights.
- Samples, interpolations, cover songs, or third-party material.
- Cover art and visual assets.
- Collaborator permissions.

The MVP can use a plain-language rights warranty instead of complex rights administration.

## Fake Upload and Verification Approach

The fake upload problem should be handled as seller fraud, not as full industry-scale rights management.

The safest MVP rule is:

Users cannot upload arbitrary music into mixtapes. Mixtape creators can only build from the approved artist catalog.

This prevents most copyright chaos and keeps the platform focused on direct artist participation.

### Verification Layers

Mixtape should separate verification into three meanings:

- Verified Artist: Mixtape has confirmed the person controls the artist profile.
- Rights Confirmed: A release has passed the platform's rights checklist and is eligible for sale.
- Trusted Seller: The artist has a clean history and may receive faster payouts or fewer manual checks.

### MVP Verification Flow

Recommended initial flow:

1. Artist is invited or applies.
2. Artist connects payout account through Stripe Connect or similar.
3. Artist proves identity/profile control through social accounts, Bandcamp/SoundCloud links, website, email domain, direct relationship, or manual approval.
4. Artist uploads release assets.
5. Artist signs/checks a rights warranty for each release.
6. Mixtape stores an audio fingerprint for duplicate detection.
7. Initial sales are subject to a payout hold.
8. After clean history, artist moves into trusted status.

### Payout Hold

To reduce fraud, new artists should have an initial payout delay, likely 14 to 30 days. This gives time for disputes, buyer reports, and manual review before funds leave the platform.

Trusted artists can receive shorter holds over time.

## Monetization Model

Mixtape should make money from purchase activity, not advertising or play count.

Primary revenue streams:

- Paid custom mixtape creation.
- Direct purchase of artist releases.
- Premium cassette customization options.
- Premium playback machines and cosmetic collection items.
- Featured creator drops or limited editions.
- Possible creator revenue share for public mixes.

### Artist Revenue

Artists should receive the lion's share of net revenue attributable to their tracks.

Potential split model for a paid mixtape:

- Gross sale price.
- Subtract taxes, payment processing, and app store fees where applicable.
- Subtract Mixtape platform fee.
- Optional creator share if the mix is public/monetized.
- Remaining artist pool is split among included tracks.

The split should be easy to explain. For MVP, avoid overly clever formulas.

Possible MVP approach:

- Direct album/release sale: artist receives a high fixed percentage of net revenue.
- User-created private mixtape: artist pool split evenly by included track, or weighted by artist-set track price.
- Public creator mix: creator receives a small curation fee, with artists still receiving the majority.

### Pricing Constraints

Small purchases split across many tracks can become uneconomic.

Mixtape should consider:

- Minimum tape price.
- Minimum per-track inclusion price.
- Maximum track count per tape at a given price tier.
- Artist-set minimums.
- Batch payouts.
- Wallet balances until payout threshold is met.

The economics must still feel generous after app store fees, payment fees, platform fees, creator shares, and taxes.

## Product Experience Principles

### Physicality

Every major interaction should feel like handling music objects:

- Cassette shelves.
- Tape cases.
- Custom labels.
- Shell colors.
- Tape reels.
- Scratches, stickers, handwriting, wear, and dust.
- Flip sides, track cards, liner notes, and dedications.

The cassette should be the product's central object, not just a decorative skin.

### Permanence

Collectors should feel that received tapes belong to them.

Important behaviors:

- Purchased or gifted tapes stay in the collection.
- Delisted music should remain available to existing owners when legally possible.
- Tapes should have visible origin: creator, sender, date, edition, artists, and notes.
- Gifted tapes should feel like artifacts with history.

### Playback

Mixtape should include a high-fidelity player and collectible playback systems.

Playback systems can emulate famous cassette decks, boomboxes, portable players, and hi-fi systems through:

- EQ curves.
- Saturation.
- Wow/flutter.
- Noise floor.
- Stereo width.
- Visual tape-window presentation.

Clean playback should always be available. Some users and artists will prefer the original master without coloration.

## MVP Scope

The MVP should prove the core loop:

Artist uploads approved music -> user creates a custom tape -> user pays -> artists receive revenue -> recipient plays and keeps the tape -> recipient is encouraged to start a collection or create a tape.

### MVP Must-Haves

- Artist onboarding by invitation/manual approval.
- Artist profile pages.
- Track/release upload and metadata.
- Rights warranty checklist.
- Basic payout setup.
- Approved catalog browsing.
- Mixtape builder using approved tracks only.
- Cassette customization: shell color, label, title, notes, and cover art.
- Purchase flow for creating/sending a tape.
- Recipient web playback link.
- User library/collection shelf.
- Basic web player with clean mode and one stylized cassette playback view.
- Artist revenue ledger.
- Admin review tools for artists/releases.

### MVP Nice-to-Haves

- Mobile app.
- 3D cassette rendering.
- Multiple playback machines.
- Public creator profiles.
- Featured mixes.
- Limited edition tape drops.
- Advanced EQ/noise profiles.
- Social feed.
- Comments and reactions.
- Download support.

### Explicit Non-Goals for MVP

- Competing with Spotify's full catalog.
- Per-play royalties.
- Open public uploads.
- Complex label/publisher accounting.
- Broad international rights management.
- NFT/blockchain ownership.
- DRM-heavy anti-copying systems.
- Algorithmic recommendation as the main product.

## Open Product Questions

- Should users be able to download audio files, or only play inside Mixtape?
- Should gifted tapes require the recipient to create an account before playback?
- Can a sender create a tape from music they already bought, or does every sent tape trigger a new purchase?
- Should mixtapes have side A / side B duration limits to preserve cassette constraints?
- How should revenue split when one tape contains tracks with different artist-set prices?
- Should artists be able to opt out of simulated tape noise or altered EQ?
- Can creators earn money from private gift tapes, public tapes only, or not at MVP?
- What happens when a collaborator disputes a release after sales occurred?
- How much customization is included in the base tape price versus sold as premium cosmetics?

## Recommended First Strategic Choice

Start as a curated, invite-only marketplace for collectible digital cassette gifts from independent artists.

Do not start as a streaming app. Do not start as an open upload platform. Do not start with complicated rights management.

The first product should make one thing feel excellent:

Someone hand-makes a beautiful digital cassette, pays for the music, sends it to a friend, and both the friend and the artists feel like something meaningful happened.
