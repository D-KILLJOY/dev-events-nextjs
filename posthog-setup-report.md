# PostHog post-wizard report

The wizard has completed a deep integration of your Next.js App Router project with PostHog analytics. The integration includes client-side event tracking using `posthog-js`, initialized via the `instrumentation-client.ts` file (the recommended approach for Next.js 15.3+). A reverse proxy has been configured to route analytics requests through your domain, improving tracking reliability by reducing ad blocker interference. Error tracking is enabled via `capture_exceptions: true`.

## Events Implemented

| Event Name | Description | File Path |
|------------|-------------|-----------|
| `explore_events_clicked` | User clicked the 'Explore Events' button to navigate to the events section | `components/ExploreBtn.tsx` |
| `event_card_clicked` | User clicked on an event card to view event details (includes event_title, event_slug, event_location, event_date properties) | `components/EventCard.tsx` |
| `nav_link_clicked` | User clicked a navigation link in the navbar (includes link_name property) | `components/Navbar.tsx` |

## Files Created/Modified

| File | Change |
|------|--------|
| `.env.local` | Created - PostHog API key and host environment variables |
| `instrumentation-client.ts` | Created - Client-side PostHog initialization |
| `next.config.ts` | Modified - Added reverse proxy rewrites for PostHog EU region |
| `components/ExploreBtn.tsx` | Modified - Added PostHog event capture |
| `components/EventCard.tsx` | Modified - Added PostHog event capture with event properties |
| `components/Navbar.tsx` | Modified - Added PostHog event capture for navigation |

## Next steps

We've built some insights and a dashboard for you to keep an eye on user behavior, based on the events we just instrumented:

### Dashboard
- [Analytics basics](https://eu.posthog.com/project/117173/dashboard/491292) - Core analytics dashboard with all insights

### Insights
- [Explore Events Button Clicks](https://eu.posthog.com/project/117173/insights/zBSVhgWW) - Tracks hero section engagement
- [Event Card Clicks](https://eu.posthog.com/project/117173/insights/PSlTkuKm) - Shows which events users are most interested in
- [Navigation Clicks](https://eu.posthog.com/project/117173/insights/WPwXXYl0) - Tracks navigation link usage patterns
- [Hero to Event Card Funnel](https://eu.posthog.com/project/117173/insights/Wgmh5m7H) - Conversion funnel from exploring to clicking events
- [Top Event Locations](https://eu.posthog.com/project/117173/insights/XGnrhzHM) - Shows which event locations attract the most interest

### Agent skill

We've left an agent skill folder in your project at `.claude/skills/nextjs-app-router/`. You can use this context for further agent development when using Claude Code. This will help ensure the model provides the most up-to-date approaches for integrating PostHog.
