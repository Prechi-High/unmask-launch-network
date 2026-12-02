# Unmask Email Outreach Sys

AI-assisted Gmail outreach management for Unmask.

## What this module does
- Organizes creator outreach into pipeline stages.
- Displays incoming conversations and thread summaries.
- Classifies replies into Interested, Follow Up, Declined, Meeting Requested, Meeting Scheduled, Wants More Info, Negotiating, Accepted, and Needs Human Response.
- Keeps human approval in the loop for outbound replies.
- Provides a clear place to connect Gmail and later Supabase/Calendar.

## Production connections
The UI is ready to sit in front of Gmail OAuth, an AI decision model, Supabase, and Google Calendar. Store OAuth secrets server-side in Vercel. Never commit refresh tokens or API keys.

## Safety
The first version does not auto-send AI replies. It prepares classification and recommended next action for human review.
