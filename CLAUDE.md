# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Development Commands

### Local Development
```bash
# Install dependencies
bundle install

# Start development server
bundle exec jekyll serve

# Start with live-reload
bundle exec jekyll serve --livereload

# Build for production
bundle exec jekyll build
```

### Content Management
Content is managed through YAML data files in `_data/`:
- `team.yml` - Team member profiles with expertise, roles, and contact info
- `projects.yml` - Project portfolios with status tracking and metadata  
- `events.yml` - Event listings with booking URLs and target audiences

## Architecture Overview

### Jekyll Configuration
- **Jekyll 4.3.2** with performance plugins (image compression, minification)
- **SEO optimization** via jekyll-seo-tag with custom meta tags
- **Multi-deployment support** (GitHub Pages, Netlify, custom server)
- **German language focus** with proper timezone and locale settings

### Content-Driven Architecture
This site uses a **data-driven approach** where all dynamic content is managed through structured YAML files rather than individual markdown files:

- Team members include animation delays for staggered loading effects
- Projects support status tracking ("Im Live-Betrieb", "Umgesetzt", "Gestartet") 
- Events can have conditional booking URLs with customizable button text and target audience specifications
- All content supports rich metadata (dates, locations, links, categories)

### CSS Architecture  
Single CSS file (`assets/css/main.css`) with **design token system**:
- CSS custom properties for consistent color palette
- Component-based sections (hero, about, team, projects, events, contact)
- **Adaptive navigation** that switches light/dark theme based on section background colors
- Mobile-first responsive design with CSS Grid/Flexbox

### JavaScript Interactions
Class-based architecture (`assets/js/main.js`) with:
- **AdaptiveNavigation class** for automatic theme switching via background color detection
- **NewsletterModal class** for newsletter overlay with URL-based auto-opening (`?newsletter=true` or `#newsletter`)
- **Intersection Observer API** for scroll-triggered animations with staggered delays
- **Error-resilient asset loading** with logo fallback system
- **Performance-optimized animations** using requestAnimationFrame

### Asset Organization
- **Images**: Organized by purpose (`/team/`, `/icons/`) with SVG icon system
- **Logo system**: Multiple versions (light/dark/SVG) with CSS fallback generation
- **Performance**: Automated image compression via Jekyll plugin

## Key Development Patterns

### Adding Team Members
Edit `_data/team.yml` with required fields:
```yaml
- name: "Full Name"
  role: "Position Title"  
  image: "/assets/images/team/filename.jpg"
  expertise: ["Skill 1", "Skill 2"]
  email: "email@oic-bielefeld.de"
  animation_delay: 0.2  # For staggered animations
```

**Deactivating a team member (e.g. left the organization):**
Add `active: false` to their entry in `_data/team.yml`. This hides them from the homepage team grid (`index.html`, filtered via `where_exp: "member", "member.active != false"`) while keeping their author page, author-card on existing posts, and `responsible` references in `_data/projects.yml` fully intact — the member stays a valid author, just not a current team card. Do **not** delete the team.yml entry, the author page in `autoren/`, or rewrite `authors`/`author` on their posts.

### Author Pages

**New as of February 2026:** Each team member has a dedicated author page at `/autoren/<slug>/` showing their profile and all their blog posts.

**URL Structure:** `/autoren/jens-edler/`, `/autoren/maria-goncalves/`, etc.

**Architecture:**
The system uses three reusable components:
- `_includes/author-card.html` - Author profile card (avatar, name, role, expertise, email)
- `_includes/post-card.html` - Blog post teaser card (used on `/beitraege/` and author pages)
- `_layouts/author.html` - Author page layout

**Author page files** live in `autoren/` (one per team member):
```yaml
---
layout: author
title: "Jens Edler"
author_name: "Jens Edler"
permalink: /autoren/jens-edler/
---
```

**How it works:**
1. The layout looks up the team member in `_data/team.yml` via `page.author_name`
2. It renders the author-card include with the `<h1>` heading level (no hero section, card starts directly below navbar)
3. It filters `site.beitraege` by author name (`authors` array or legacy `author` field) and displays post-cards sorted by date (newest first)
4. Retrospective posts (`is_retrospective: true`) are excluded from the listing
5. If no posts exist, a fallback message is shown

**Author-Card Include Parameters:**
- `linked` (boolean) - Wraps card in a link to the author page. `true` on blog posts, `false` on the author page itself
- `heading` (string) - `"h1"` on author pages, defaults to `"h3"` on blog posts

**Slug Generation:**
The author-card include generates URLs using `slugify: "latin"` to convert special characters to ASCII:
- "Maria Gonçalves" → `maria-goncalves`
- "Jiří Dvořák" → `jiri-dvorak`

The permalink in the author page front matter must match this output.

**Renaming a team member (e.g. after marriage):**
The name is matched as an exact string in several places, so all of them must change together: `_data/team.yml` (`name`, `email`), `autoren/<slug>.md` (`title`, `author_name`, `permalink` + file name), `authors`/`author` in every post in `_beitraege/` and `_methoden/`, and `responsible` in `_data/projects.yml`. Keep the old author URL alive with a small redirect page (`layout: null` + `<meta http-equiv="refresh">`, `sitemap: false`), see `autoren/tatjana-dzepina.html` (Tatjana Džepina → Tatjana Giorgio, October 2026).

**On blog posts (`_layouts/post.html`):**
Author cards are clickable and link to the author page. Posts can use `authors` (array) for multiple author cards, or legacy `author` (string) for a single card. Hover effect: `translateY(-3px)` lift with shadow. The email contact link is hidden on linked cards (shown only on the author page itself).

**Adding a new team member:**
1. Add the member to `_data/team.yml`
2. Create `autoren/<slug>.md` with the front matter above
3. The author page works immediately, even without posts (shows fallback)

**Important:** Author pages are **not auto-generated**. Every team member needs a manually created markdown file in `autoren/`. All current team members already have pages. If a new member is added to `team.yml`, a corresponding author page must be created — otherwise the author-card link on their posts leads to a 404.

**Navigation:** Author pages do **not** appear in the site navigation. They are only reachable via author-card links on blog posts.

### Methodenkoffer Posts (separate collection)

**New as of July 2026:** Method write-ups ("Methodenkoffer") live in their own Jekyll collection, `methoden`, so they render exactly like regular blog posts but never appear in the main `/beitraege/` feed.

**Why a separate collection instead of a flag on `beitraege`:** `beitraege.html` and `_layouts/author.html` both iterate explicitly over `site.beitraege`. A new collection is invisible to that loop by construction — no `is_retrospective`-style exclusion flag needed to keep the main feed clean.

**Collection config** (`_config.yml`):
```yaml
collections:
  methoden:
    output: true
    permalink: /methoden/:name/

defaults:
  - scope:
      path: ""
      type: "methoden"
    values:
      layout: "post"
      coming_soon: true   # see "Coming-soon placeholder" below
      sitemap: false
```

**Content location:** `_methoden/<name>.md`, using the exact same front matter as `_beitraege/` (`title`, `teaser`, `authors`, `categories`, `date`, `header_image`, etc.). Since `layout: post` is applied via defaults, method posts get the identical rendering as blog posts — header image, author card, confetti, CTA buttons, everything.

**Listing page:** `methoden.html` (permalink `/methoden/`) is a standalone page copied from the same structural pattern as `open-innovation-hour.html` / `ki-zivilgesellschaft.html` (navbar, hero, info section, contact section). Where those pages show an events grid, this page loops over `site.methoden` and renders each entry with the existing `post-card.html` include:
```liquid
{% assign methoden_beitraege = site.methoden | where_exp: 'm', 'm.coming_soon != true' | sort: 'date' | reverse %}
{% for beitrag in methoden_beitraege %}
    {% include post-card.html beitrag=beitrag %}
{% endfor %}
```
No new card/include was needed — `post-card.html` already works with any object exposing `title`/`teaser`/`authors`/`date`/`url`, regardless of source collection. The `where_exp` filter hides not-yet-released methods (see below); with none released yet, the page shows its "Koffer wird gepackt" fallback.

**Author page integration:** `_layouts/author.html` was updated to include method posts in an author's post listing, again filtering out not-yet-released ones:
```liquid
{% assign visible_methoden = site.methoden | where_exp: "m", "m.coming_soon != true" %}
{% assign sorted_beitraege = site.beitraege | concat: visible_methoden | sort: "date" | reverse %}
```
`is_retrospective` filtering still applies identically to both sources.

**Coming-soon placeholder (`coming_soon`):**
Since QR codes point at individual method URLs before the write-ups are finished, every method URL must resolve — but a bare page with only front matter and no body should not be shown as real content. The `coming_soon` flag handles this:

- Set to `true` for the **whole collection** via the `_config.yml` default above — no per-file edits needed, and it also covers any newly added `_methoden/*.md`.
- When `coming_soon` is truthy, `_layouts/post.html` renders `{% include methoden-coming-soon.html %}` (a friendly, quirky "wird gerade noch eingepackt" card with a single "Zur Website" CTA to `/`) **instead of** `{{ content }}`, and skips the related-post banner and the author card.
- The same flag drives exclusion everywhere else: `data-pagefind-ignore` on `<main class="post-content">` (search), `<meta name="robots" content="noindex, nofollow">` in `_includes/head.html` (guarded by `page.noindex or page.coming_soon`), `sitemap: false` (config default), and the `where_exp` filters on `methoden.html` and `_layouts/author.html`.
- **To release a method:** in that one file's front matter set `coming_soon: false` **and** `sitemap: true`, then add the body content. Only that URL flips to the real post; every other method stays on the placeholder.

**Adding a new method post:**
1. Create `_methoden/<slug>.md` with standard post front matter
2. Until you set `coming_soon: false` + `sitemap: true` in its front matter, the URL is reachable but shows the coming-soon placeholder and is hidden from `/methoden/`, author pages, search and the sitemap
3. Once released, it appears on `/methoden/` and (if authored by a known team member) on that author's `/autoren/<slug>/` page
4. It will never appear on `/beitraege/` — this is automatic, not a flag you need to set

### Adding Projects
Edit `_data/projects.yml` with status tracking:
```yaml
- title: "Project Name"
  tag: "Category"
  description: "Project description..."
  status: "Im Live-Betrieb"  # or "Umgesetzt", "Gestartet"
  responsible: "Team Member Name"
  date: "2024"
  link: "https://optional-url.com"  # Optional
```

### Adding Events
Edit `_data/events.yml` with all event details:
```yaml
- title: "Event Title"
  description: "Event description..."
  date: "2025-08-15"
  time: "18:00"
  duration: "2 Stunden"
  location: "Innovation Office, Niederwall 23"
  category: "Workshop"  # or "Vortrag", "Meetup", etc.
  target_audience: "Alle Bürger*innen"
  cost: "Kostenlos"
  booking_url: "https://pretix.eu/..."  # Optional
  link_text: "Anmelden"  # Optional, fallback: "Anmelden"
  featured: true  # or false
  topic: "ki-zivilgesellschaft"  # Optional, für thematische Landing-Pages
```

**Event Parameters:**
- `link_text`: Custom text for the booking button (optional, defaults to "Anmelden" if omitted)
- `booking_url`: If provided, displays button with link_text or "Anmelden"
- `featured`: Controls prominence on event pages
- `topic`: Thematic grouping for filtered event pages (optional, e.g., "ki-zivilgesellschaft", "digitalisierung")

### Creating Thematic Event Landing Pages
For specialized event pages that show only events from a specific topic, use the topic filtering system:

**Filter Logic Example** (from `ki-zivilgesellschaft.html`):
```liquid
{% assign today = 'now' | date: '%Y-%m-%d' %}
{% assign ki_events = site.data.events | where: 'topic', 'ki-zivilgesellschaft' | sort: 'date' %}

<!-- Upcoming events -->
{% assign upcoming_events = ki_events | where_exp: 'event', 'event.date >= today' %}

<!-- Past events (reverse chronological) -->
{% assign past_events = ki_events | where_exp: 'event', 'event.date < today' | sort: 'date' | reverse %}
```

**Features:**
- **Topic-based filtering**: Only shows events matching the specified topic
- **Dual sections**: Separate display for upcoming and past events
- **Consistent styling**: Uses the same event-card components as the main events page
- **Reusable pattern**: Can be applied to other thematic landing pages

**Topic Values:**
- `"ki-zivilgesellschaft"`: KI und Zivilgesellschaft event series
- `"digitalisierung"`: Digitization-focused events
- `"innovation"`: Innovation workshops and talks
- Add new topics as needed for future landing pages

### Event Display Logic on Homepage

**New as of November 2025:** The homepage (`index.html`) uses intelligent filtering to show upcoming events or a fallback message.

**Filter Logic:**
```liquid
{% assign today = 'now' | date: '%Y-%m-%d' %}
{% assign all_events = site.data.events | sort: 'date' %}

{% comment %} Filter upcoming events {% endcomment %}
{% assign upcoming_events = "" | split: "" %}
{% for event in all_events %}
    {% assign event_date = event.date | date: '%Y-%m-%d' %}
    {% if event_date >= today %}
        {% assign upcoming_events = upcoming_events | push: event %}
    {% endif %}
{% endfor %}

{% if upcoming_events.size > 0 %}
    <!-- Show events grid -->
{% else %}
    <!-- Show fallback message and newsletter CTA -->
{% endif %}
```

**How It Works:**
1. **Filter first**: Creates `upcoming_events` array containing only future events
2. **Check size**: Tests if `upcoming_events.size > 0` (not just if events exist)
3. **Conditional display**:
   - **If upcoming events exist**: Shows events grid with all future events
   - **If no upcoming events**: Shows "Keine kommenden Veranstaltungen" message with newsletter CTA

**Key Difference from Previous Implementation:**
- ❌ **Old**: Checked if any events exist in `events.yml`, then filtered inside loop
- ✅ **New**: Filters upcoming events first, then checks if filtered array has items
- **Result**: Fallback message correctly displays when all events are in the past

**Implementation Location:** `index.html:246-318`

### Adding Image Galleries
Use the gallery include for GitHub Pages compatibility:

**Automatic mode (recommended for multiple images):**
```markdown
{% include gallery.html folder="/assets/images/folder/" %}
```

**Manual mode (for specific images with custom captions):**
```markdown
{% include gallery.html
   images="image1.jpg|Optional caption 1,image2.jpg|Another caption,image3.jpg"
   folder="/assets/images/folder/" %}
```

**Gallery Features:**
- **Automatic folder loading** (new as of October 2025): Omit `images` parameter to load all images from folder
- **Pinterest-style masonry layout** with responsive grid (5→3→2→1 columns)
- **Enhanced lightbox** with arrow navigation and keyboard support (←/→ keys)
- **Touch gestures** for mobile (swipe left/right to navigate)
- **Image preloading** for smooth navigation experience
- **Captions support** with `|` separator (auto-generated from filename if omitted)
- **Progressive enhancement** - works without JavaScript for basic image display
- **Gallery isolation**: Multiple galleries on same page are kept separate in lightbox navigation

**Implementation Details:**
- **Unique gallery IDs**: Gallery ID is generated from folder path to ensure separation between multiple galleries
- **Automatic image detection**: Uses Jekyll's `site.static_files` to find all images (jpg, jpeg, png, gif, webp) in specified folder
- **Alphabetical sorting**: Auto-loaded images are sorted alphabetically (use numerical prefixes for custom order: `01-first.jpg`, `02-second.jpg`)
- **Manual override**: Use `gallery_id` parameter to explicitly set gallery ID if needed

### Blog Post Header Images
Blog posts can have a full-width header image with optional copyright credit:

```yaml
---
title: "Event Title"
header_image: "/assets/images/events/event-header.jpg"
header_image_credit: "© Fotograf Name / Quelle"  # Optional
---
```

**With Link (Markdown supported):**
```yaml
header_image_credit: "© [Max Mustermann](https://unsplash.com/@max) / Unsplash"
```

**Header Image Features:**
- **Full-width display**: Image spans entire header area with gradient overlay
- **Copyright credit**: Optional `header_image_credit` field displays attribution
- **Markdown support**: Links can be added using standard Markdown syntax
- **Credit positioning**: Bottom-right corner, semi-transparent background
- **Responsive design**: Credit adjusts size and position on mobile devices

**Implementation Details:**
- Credit element uses `backdrop-filter: blur(4px)` for readability
- Markdown is processed via `markdownify` filter
- Links are styled white with underline for visibility
- z-index ensures credit appears above overlay but below content
- Mobile breakpoint reduces font size and padding

### Adding Images with Captions in Blog Posts
**New as of January 2025:** Images in blog posts now support automatic caption display using the title attribute:

```markdown
![Alt text for accessibility](/assets/images/image.jpg "Visible caption text")
```

**Image Caption System:**
- **Alt text** (between `[]`): Used for accessibility and screen readers
- **Title attribute** (between `""`): Automatically displayed as visible caption below image
- **Lightbox integration**: Title text is shown in enlarged view instead of alt text
- **Automatic styling**: Captions are styled with italic font and proper spacing
- **Optional**: Images without title attribute work normally without captions

**Implementation Details:**
- CSS class `.image-caption` for styling captions
- JavaScript automatically creates caption elements for images with title attributes
- Optimized spacing: Image margin adjusted to bring caption closer to image
- Responsive design: Captions adapt to all screen sizes

### Konfetti-Belohnung am Ende von Blogbeiträgen

**Neu seit April 2026:** Wer einen Blogbeitrag vollständig liest, wird am Ende mit einem Konfetti-Effekt belohnt. Der Effekt ist opt-in und muss im Front Matter des jeweiligen Beitrags aktiviert werden:

```yaml
---
confetti: true
---
```

**Funktionsweise:**
- Am Ende des Post-Inhalts in `_layouts/post.html` sitzt ein unsichtbares Sentinel-Element (`<div id="post-end">`), das nur gerendert wird wenn `confetti: true` gesetzt ist
- Ein `IntersectionObserver` beobachtet dieses Element und feuert, sobald es den Viewport erreicht
- Die Bibliothek [`canvas-confetti`](https://github.com/catdad/canvas-confetti) wird dann lazy per Script-Tag-Injection geladen
- Der Effekt wird nur einmal ausgelöst (`unobserve` nach dem ersten Trigger)
- Bei `prefers-reduced-motion: reduce` wird der Effekt übersprungen

**Lokale Bibliothek:**
`canvas-confetti` liegt als `assets/js/confetti.browser.js` (nicht über CDN eingebunden).

**CSP-Hinweis:**
`canvas-confetti` nutzt einen Web Worker über eine `blob:`-URL. Dafür ist `worker-src 'self' blob:` in der CSP in `_includes/head.html` erforderlich.

**Konfetti-Parameter** (in `_layouts/post.html`):
```javascript
confetti({
    particleCount: 150,
    spread: 120,
    origin: { y: 0.75 },
    colors: ['#00b3a7', '#666cde', '#fff564', '#ff6b6b', '#ffa94d', '#a9e34b', '#74c0fc', '#f783ac', '#ffffff']
});
```

---

### Adding Quote Blocks
**New as of October 2025:** For embedding styled quotes in blog posts:
```markdown
{% include quote.html
   text="The quote text goes here."
   author="Optional source or author name" %}
```

**Quote Block Component:**
- **Reuses 404 page design**: Same styling as the Douglas Adams quote on the 404 error page
- **Visual elements**: Large decorative quotation mark, white card with shadow, blue accent border
- **Flexible layout**: Works with or without author attribution
- **Responsive design**: Adapts to all screen sizes with mobile-optimized spacing

**Parameters:**
- `text`: Quote text (required)
- `author`: Source/author attribution (optional) - displayed right-aligned below quote

**Implementation Details:**
- Component file: `_includes/quote.html`
- Self-contained styling within component (no main.css dependencies)
- CSS uses design token variables: `--primary-turquoise`, `--secondary-blue`, `--text-dark`, etc.
- Responsive breakpoints at 768px and 480px
- Font size scales from 1.3rem (desktop) to 1.1rem (mobile)

**Example Usage:**
```markdown
{% include quote.html
   text="Innovation unterscheidet zwischen einem Anführer und einem Verfolger."
   author="Steve Jobs" %}
```

### Adding CTA Buttons in Blog Posts
**New as of February 2026:** For embedding styled call-to-action buttons in blog posts:
```markdown
{% include cta-button.html text="Download PDF" url="/assets/downloads/file.pdf" download=true %}
```

```markdown
{% include cta-button.html text="Visit Project" url="https://example.com" new_tab=true %}
```

**CTA Button Component:**
- **Reuses existing `.cta-button` styles** from `main.css` (lines 678-736) - no duplicate CSS
- **Yellow-green gradient** with hover animation matching the homepage hero
- **Centered layout** with proper spacing for blog content
- **Download support** with inline SVG icon

**Parameters:**
- `text`: Button label text (required)
- `url`: Link target - internal path or external URL (required)
- `download`: Shows download icon and sets HTML `download` attribute (optional)
- `secondary`: Uses secondary button style - transparent with white border (optional)
- `new_tab`: Opens link in new tab with `rel="noopener noreferrer"` (optional)

**Implementation Details:**
- Component file: `_includes/cta-button.html`
- Self-contained styling within component (following `quote.html` pattern)
- Wrapper `.post-cta-container` overrides hero animation (`opacity: 1`, `animation: none`)
- Download icon is inline SVG (Feather icons style, consistent with codebase)
- CSS uses flexbox centering with `margin: 2.5rem 0` for spacing

**Example Usage:**
```markdown
{% include cta-button.html text="Download Handreichung" url="/assets/downloads/handreichung.pdf" download=true %}
```

### Adding Pretix Event Widgets
For embedding event registration forms directly in blog posts:
```markdown
{% include pretix-widget.html event="event-name" %}
```

**Optional Parameters:**
```markdown
{% include pretix-widget.html event="ki-zivil-4" items="123,124" voucher="GUTSCHEIN2025" %}
```

**Widget Features:**
- **Direct registration** without leaving the website
- **Responsive design** optimized for all screen sizes
- **Automatic localization** in German
- **On-demand loading** - CSS/JS only loaded when widget is used
- **Mobile-optimized** checkout flow
- **Consistent styling** integrated with website design

**Parameters:**
- `event`: Pretix event name (required) - only the event identifier, e.g., "ki-zivil-4"
- `items`: Specific ticket IDs to display (optional) - comma-separated list
- `voucher`: Pre-fill voucher code (optional)
- `disable-vouchers`: Set to "true" to hide voucher input (optional)

### Linking Event Announcements and Retrospectives

**New as of October 2025:** Event announcements and retrospectives can be elegantly linked without cluttering the blog overview!

#### Workflow:

**1. Create Event Announcement:**
Create a regular blog post for the event announcement in `_beitraege/`:
```markdown
---
title: "KI Workshop for Associations"
teaser: "Learn how AI can support your association work"
authors:
  - "Sarah Mueller"
category: "Events"
date: 2025-08-15
---

Event details, registration form, etc.
```

**2. After Event: Create Retrospective:**
Create a new post with "-rueckschau" suffix:
```markdown
---
title: "KI Workshop for Associations - Retrospective"
teaser: "An inspiring evening with many practical insights"
authors:
  - "Sarah Mueller"
category: "Events"
date: 2025-08-20
related_post: "ki-workshop-vereine"
is_retrospective: true
---

Event recap, photos, summary, etc.
```

**3. Link Posts Together:**
Add to the **original announcement post**:
```yaml
retrospective_post: "ki-workshop-vereine-rueckschau"
```

#### Key Parameters:

- **`is_retrospective: true`**: Marks post as retrospective
  - Retrospectives are **filtered out** from `/beitraege/` overview page
  - Accessible via banner link or direct URL only

- **`related_post: "filename"`**: Links back to announcement
  - Automatically displays "📅 Event Announcement" banner with link

- **`retrospective_post: "filename"`**: Links to retrospective
  - Automatically displays "📸 Event Retrospective Available" banner with link

#### Implementation Details:

**Banner Component:** `_includes/related-post-banner.html`
- Automatically included in `_layouts/post.html`
- Bidirectional linking with visual banners
- Responsive design with slide-in animation
- Different color schemes for announcement vs. retrospective

**Filtering:** `beitraege.html`
```liquid
{% for beitrag in sorted_beitraege %}
{% unless beitrag.is_retrospective %}
  <!-- Only show non-retrospective posts -->
{% endunless %}
{% endfor %}
```

**Benefits:**
- Clean blog overview (only announcements visible)
- No lost content (retrospectives accessible via links)
- Automatic visual connection between related posts
- Optional system (only use when needed)

### Category Filter System for Blog Posts

**New as of October 2025:** The `/beitraege/` page includes an interactive category filter system with full accessibility support!

#### Features:

**Filter Functionality:**
- **Dynamic filtering** by blog post categories
- **URL parameter support** - filters can be shared via URL (`?filter=kategorie`)
- **Automatic counting** - shows number of posts per category
- **Smooth animations** - staggered card appearance when filtering
- **Keyboard navigation** - full arrow key support for accessibility
- **Screen reader support** - ARIA labels and live region announcements

**Visual Design:**
- **Gradient active state** with turquoise-to-blue gradient
- **Hover effects** with shimmer animation
- **Responsive layout** - wraps gracefully on mobile devices
- **Count badges** - automatically hidden on very small screens
- **Focus indicators** - yellow outline for keyboard navigation

#### Implementation:

**HTML Structure** (`beitraege.html`):
```liquid
<!-- Automatic category detection -->
{% assign all_categories = site.beitraege | where_exp: "item", "item.is_retrospective != true" | map: 'category' | uniq | compact | sort %}

<!-- Filter buttons with accessibility -->
<nav aria-label="Beiträge filtern" class="filter-section fade-in">
    <div role="radiogroup" aria-label="Kategorie auswählen" class="filter-buttons">
        <button role="radio"
                aria-checked="true"
                class="filter-btn active"
                data-filter="all">
            Alle <span class="filter-count">({{ site.beitraege.size }})</span>
        </button>

        {% for category in all_categories %}
            <button role="radio"
                    class="filter-btn"
                    data-filter="{{ category | slugify }}">
                {{ category }} <span class="filter-count">(count)</span>
            </button>
        {% endfor %}
    </div>
</nav>

<!-- Blog cards with category data attribute -->
<div class="project-card" data-category="{{ beitrag.category | slugify }}">
    <!-- Card content -->
</div>
```

**JavaScript Class** (`assets/js/main.js:668-887`):
```javascript
class BeitraegeFilter {
    // Handles filtering logic, animations, keyboard navigation
    // Updates URL parameters and announces changes to screen readers
}
```

**Key Methods:**
- `applyFilter(filter)` - Applies selected filter with animations
- `setupKeyboardNavigation()` - Arrow keys, Home/End navigation
- `updateResultCount()` - Updates and announces filter results
- `checkURLParameter()` - Restores filter from URL on page load

**CSS Styling** (`assets/css/main.css:2005-2206`):
- `.filter-section` - Container with responsive margins
- `.filter-btn` - Button styling with transitions
- `.filter-btn.active` - Gradient background for active filter
- `.filter-count` - Badge styling for post counts

#### Usage:

**Adding Categories to Blog Posts:**
Simply add a `category` field in the front matter:
```yaml
---
title: "Blog Post Title"
category: "Workshop"  # or "Events", "Tutorial", etc.
---
```

**URL Filtering:**
Users can share filtered views via URL:
- All posts: `/beitraege/`
- Filtered: `/beitraege/?filter=workshop`

**Keyboard Shortcuts:**
- **Arrow keys / Tab**: Navigate between filters
- **Enter / Space**: Activate selected filter
- **Home / End**: Jump to first/last filter

#### Accessibility Features:

- **ARIA roles**: `radiogroup` for filter buttons with `aria-checked` states
- **Screen reader announcements**: Live region updates on filter changes
- **Keyboard focus management**: Proper tabindex handling
- **Reduced motion support**: Animations disabled for users with motion sensitivity
- **Semantic HTML**: `<nav>` with descriptive labels

#### Integration with Retrospectives:

The filter system **automatically excludes** retrospective posts (marked with `is_retrospective: true`) from:
- Category counting
- Filter results
- "Alle" button count

This ensures clean category organization while keeping retrospectives accessible via linked announcements.

### Newsletter Direct Links

**New as of November 2025:** The newsletter modal can be opened directly via URL parameters or hash fragments.

**Use Cases:**
- Email campaigns linking directly to newsletter signup
- Social media posts with direct registration
- QR codes at events
- External marketing materials

**URL Formats:**
- **URL Parameter** (recommended): `?newsletter=true`
  - Example: `https://oic-bielefeld.de/?newsletter=true`
  - Example: `https://oic-bielefeld.de/beitraege/?newsletter=true`

- **Hash Fragment**: `#newsletter`
  - Example: `https://oic-bielefeld.de/#newsletter`
  - Example: `https://oic-bielefeld.de/events/#newsletter`

**Implementation Details:**
- JavaScript class: `NewsletterModal` in `assets/js/main.js:948-1002`
- Method: `checkURLForAutoOpen()` (line 979-991)
- Auto-opens modal on page load when URL contains parameter/hash
- Compatible with all existing modal functionality (ESC key, overlay click, close button)
- Works on all pages where the newsletter modal is present

**Technical Notes:**
- Uses `URLSearchParams` API for parameter detection
- Hash detection via `window.location.hash`
- Modal opens automatically after DOM ready
- No interference with regular modal triggers

### Styling Considerations
- **Background color detection**: Navigation automatically adapts to section backgrounds
- **Animation delays**: Use consistent staggered timing (0.1s, 0.2s, 0.3s increments)
- **Color system**: Always use CSS custom properties from design token system
- **Error handling**: Logo and image loading includes graceful fallbacks

### Navbar Style Configuration

**New as of February 2026:** The navbar supports two visual styles, configurable via `_config.yml`:

```yaml
# Floating Island navbar (default)
navbar_style: "island"

# Standard full-width navbar
navbar_style: "standard"
```

**Important:** Changing `navbar_style` requires a Jekyll server restart (not just live-reload).

**Both styles share:**
- **Türkis-tinted glass effect** on scroll (dark-theme: `rgba(0, 179, 167, 0.1)`, light-theme: `rgba(0, 179, 167, 0.06)`)
- **Light-theme tint from the start** — visible on pages with white backgrounds (e.g., `/beitraege/`)
- **Gradient accent line** (Türkis → Blau) at the bottom of the scrolled navbar via `::after` pseudo-element
- **Adaptive theme switching** between dark-theme and light-theme based on background color detection
- **Box-shadow** for depth on scroll

**Island style (`navbar_style: "island"`):**
- On scroll (>50px), navbar morphs into a floating island:
  - `max-width: 1200px` with `margin: 0 auto` (centered)
  - `border-radius: 16px` (rounded corners)
  - `top: 12px` (floats below browser edge)
  - `width: calc(100% - 48px)` (24px padding on each side)
- Smooth CSS transition via existing `0.4s cubic-bezier`
- **Mobile (≤900px):** Island sizing disabled (full width, no radius), tint + shadow preserved

**Standard style (`navbar_style: "standard"`):**
- Full-width navbar at all times, only tint + shadow changes on scroll

**Implementation Details:**
- CSS class `.navbar-island` is conditionally added via Liquid: `{% if site.navbar_style == 'island' %} navbar-island{% endif %}`
- Island-specific CSS rules target `.navbar-island.scrolled` only
- All 7 navbar instances updated: `index.html`, `_layouts/post.html`, `_layouts/page.html`, `_layouts/author.html`, `beitraege.html`, `404.html`, `ki-zivilgesellschaft.html`
- No JavaScript changes needed — the existing `.scrolled` class toggle at >50px scroll works for both styles

**Theme detection on blog posts:**
- Post layout (`_layouts/post.html`) starts with `dark-theme` (matching the colored post header)
- `AdaptiveNavigation` in `main.js` observes `section:not(.post-author), .post-header, .post-content` elements
- When scrolling past the post header into the white content area, navbar switches to `light-theme` automatically
- The outer `<main id="main">` from `default.html` is intentionally excluded to prevent false theme switches near the footer

### Suchfunktion (Pagefind)

**Neu seit März 2026:** Die Website hat eine vollständige clientseitige Volltextsuche unter `/suche/` auf Basis von [Pagefind](https://pagefind.app).

**Architektur:**
- `suche.html` – Eigenständige Seite (`layout: default`) mit 404-inspiriertem Design (schwebendes „Suche"-Heading)
- Pagefind-Index liegt in `_site/pagefind/` (wird bei jedem Build neu generiert)
- Suchicon in der Navbar auf allen 7 Seiten/Layouts (`.nav-search-btn`)

**Lokaler Workflow:**
```bash
# Nach jedem Jekyll-Rebuild den Index neu generieren:
npx pagefind --site _site
```

**Vom Index ausgeschlossen** (via `data-pagefind-ignore`):
- Autoren-Übersichtsseiten (`_layouts/author.html` → `<main data-pagefind-ignore>`)
- Beiträge-Übersicht (`beitraege.html` → `<section data-pagefind-ignore>`)
- Die Suchseite selbst (`suche.html` → `<div class="search-page" data-pagefind-ignore>`)

**Design-Integration:**
- Pagefind CSS Custom Properties überschrieben in `suche.html` (`--pagefind-ui-primary`, `--pagefind-ui-font` etc.)
- „Mehr Ergebnisse laden"-Button: identisches Styling wie `.cta-button` (gelb-grüner Gradient, `border-radius: 50px`)
- Treffer-Highlighting: `--primary-yellow` (#fff564)

**GitHub Actions (noch ausstehend):**
Der lokale Workflow funktioniert über manuelles `npx pagefind`. Für Production muss ein GitHub Actions Workflow erstellt werden, der nach `bundle exec jekyll build` den Befehl `npx pagefind --site _site` ausführt und dann nach GitHub Pages deployt. Dazu muss in GitHub Settings → Pages die Source von „Deploy from a branch" auf „GitHub Actions" umgestellt werden.

**Navbar-Suchbutton (`.nav-search-btn`):**
- CSS in `assets/css/main.css` (nach `.mobile-menu-btn`-Styles)
- Transparenter Hintergrund, kein Rahmen — passt sich `dark-theme`/`light-theme` automatisch an
- SVG: Feather Icons Lupe (20×20px)

### SEO & Performance
- **Meta tags**: Managed via `_includes/head.html` with preconnect optimization
- **German language**: Content structure optimized for German municipal website requirements
- **Legal compliance**: Includes proper Impressum/Datenschutz pages
- **Asset optimization**: Images automatically compressed, CSS/JS minified on build
- Always assume, that a Jekyll with Livereload ist running in the background for testing purposes.

### Content Security Policy (CSP)

**Seit April 2026** hat die Site einen CSP-`<meta>`-Tag in `_includes/head.html`.

**Wichtig:** Wenn eine neue externe Ressource eingebunden wird (Script, Stylesheet, iframe, Bild von einer fremden Domain), muss die CSP dort manuell erweitert werden.

Aktuell erlaubte externe Quellen:

| Direktive | Erlaubte Domains |
|---|---|
| `script-src` | `pretix.eu`, `cdn.jsdelivr.net` + `'unsafe-inline'`, `'unsafe-eval'` |
| `style-src` | `pretix.eu` + `'unsafe-inline'` |
| `font-src` | nur `'self'` (lokale Fonts) |
| `frame-src` | `www.bielefeld.de`, `pretix.eu`, `www.youtube.com` |
| `img-src` | `img.youtube.com`, `data:` |
| `connect-src` | `pretix.eu` (Widget-API) |
| `worker-src` | `'self'`, `blob:` (canvas-confetti Web Worker) |

**Beispiel:** Ein neues Embed von Vimeo würde `https://player.vimeo.com` zu `frame-src` erfordern.

Nach CSP-Änderungen immer im Browser testen: DevTools → Console auf `Content-Security-Policy`-Fehler prüfen.
