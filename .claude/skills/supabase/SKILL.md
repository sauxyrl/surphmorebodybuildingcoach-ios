# Supabase Skill — Surphmore Bodybuilding Coach

## Stack
- Backend/DB: Supabase
- AI Coach: Claude Haiku via Supabase Edge Functions
- Auth: Supabase Auth (JWT)

## Critical Rules — Never Violate

### verifyJWT
- `verifyJWT` must ALWAYS be `true` in all Edge Functions
- This was a previously resolved bug — reverting it breaks AI coach authentication entirely
- Do not change this under any circumstance, even for debugging
- If AI coach stops working, check verifyJWT FIRST before touching anything else

### Error Handling
- Always surface errors properly — no silent error-swallowing fallbacks
- Every Edge Function must return meaningful error responses
- Never catch an error and return a 200 with empty/null data

## Edge Functions
- AI coach runs via Supabase Edge Functions (Deno runtime)
- Functions are deployed via Supabase CLI: `supabase functions deploy <function-name>`
- Local testing: `supabase functions serve`

## Database Rules
- All weight values stored in lbs — never kg
- Do not add columns that store kg values
- Unit conversion is display-only, handled on the frontend

## Common Debugging Checklist
If AI coach is not responding:
1. Check verifyJWT is true in the Edge Function
2. Check Supabase dashboard → Edge Functions → Logs for errors
3. Verify the user is authenticated before the function call
4. Check that the Claude API key is set in Supabase secrets (not hardcoded)

## Supabase CLI Commands
```bash
# Deploy a function
supabase functions deploy <function-name>

# View function logs
supabase functions logs <function-name>

# Serve locally for testing
supabase functions serve

# Set a secret
supabase secrets set MY_SECRET=value
```

## Environment Variables / Secrets
- Claude API key must be stored as a Supabase secret, never hardcoded
- Access in Edge Functions via `Deno.env.get('ANTHROPIC_API_KEY')`
