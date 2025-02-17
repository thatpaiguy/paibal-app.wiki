# PAIBAL: Volleyball Matchmaking App  
**Premise**: A flexible, gamified platform for organizing volleyball leagues with weekly "season" matches, playoffs, and paid/free tournaments.  

---

## Core Features  
### 1. Season Structure  
- **Double-Elimination Bracket**: Still considering this format.  
- **Match Formats**: Best-of-3 or Best-of-5 games (leaning toward Best-of-5 for competitiveness).  

### 2. Tournament Types  
- **Free Tournament**:  
  - No entry fee, no referees, optional leaderboard ranking.  
- **Paid Tournament**:  
  - **Real Money Option**:  
    - Tiered entry fees (e.g., $20, $50, $100 leagues) with a small platform cut.  
    - Payouts in real money or **Pai Points** (redeemable for merch like custom sweatshirts).  
  - **Pai Points-Only Option**:  
    - Entry fees and rewards use Pai Points (no real money involved).  
    - Pai Points can be earned through gameplay, volunteering as a ref, or purchased.  

### 3. Key Aspects  
- **Flexible Scheduling**: Teams coordinate match times/locations independently.  
- **Gamified Leaderboard**:  
  - ELO/MMR ranking system.  
  - Video game-inspired UI (e.g., tiers like Bronze/Silver/Gold or B/BB/A/AA/Open).  
- **User Accounts**: Required for participation.  

---

## Problems & Solutions  
### 1. Refs and Fair Score-Keeping  
- **Honor System for Free Tournaments**: No refs; rely on trust.  
- **Paid Tournament Solutions**:  
  - **Volunteer Refs**:  
    - Users can volunteer to ref matches in their area.  
    - Incentivize with Pai Points or credits toward future paid tournaments.  
    - Teams must verify the ref’s presence (via app check-in or post-match survey).  
  - **Fallback Options**:  
    - Teams can agree to replay disputed points/games or bring their own ref.  
    - If refs no-show, teams can play without them (scores require mutual agreement).  
  - **Security Risks**:  
    - Potential for refs/teams to collude or exploit the system.  
    - "Goodwill" system (see below) to penalize bad actors.  

- **Less Feasible Ideas**:  
  - Require video footage of matches for dispute resolution (slow and impractical).  

---

### 2. League/Season Structure  
- **Sign-Up Deadlines**:  
  - Leagues start only when a minimum number of teams join (e.g., 8 teams).  
  - "Queue" system similar to video games (e.g., fill a lobby to start).  
- **Season Duration**:  
  - Example: 8-week season (6 weeks of round-robin matches + 2 weeks of playoffs).  
- **Ongoing vs. Fixed Seasons**:  
  - Undecided whether leagues are always open or have fixed start/end dates.  

---

### 3. Gendered/Coed Leagues  
- **Unresolved**: How to handle team composition (all-male, all-female, coed).  
- **Future Consideration**: Allow users to create custom rulesets.  

---

## User Flow Example  
1. **Account Creation**: Users and teammates create accounts.  
2. **Team Formation**:  
   - Teams of 4 (grass volleyball 4v4) with a designated captain.  
3. **League Selection**:  
   - Choose free or paid league.  
   - Paid league teams coordinate refs (volunteer or self-provided).  
4. **Weekly Matches**:  
   - Teams agree on time/location (e.g., sand court, indoor gym).  
   - **Check-In**: Location verified via phone GPS.  
   - **Post-Match**:  
     - Both teams submit scores.  
     - Complete a survey rating opponents’ sportsmanship and ref reliability.  
5. **Playoffs**: Top teams advance to semifinals/finals.  

---

## Miscellaneous Ideas  
- **Goodwill System**:  
  - Users earn "Goodwill" scores based on sportsmanship and reliability.  
  - Low scores result in strikes (3 strikes = suspension/ban).  
- **No-Show Policy**:  
  - Automatic forfeit if a team can’t field enough players (no substitutes).  
  - Penalizes "Goodwill."  
- **Team Roles**:  
  - Should teams have fixed captains or rotate? (Undecided.)  
- **Security**: Prioritize cybersecurity for payments, Pai Points, and user data.  

---

## Future Features  
1. **Multi-Sport Support**: Expand to basketball, soccer, video games, etc.  
2. **Custom Rules**: Let users define game-specific rules.  
3. **Pickup Play**: Ad-hoc match requests outside leagues.  
4. **Social Features**:  
   - Direct messaging between users.  
   - Spectator modes or betting systems.  
5. **Merch Store**: Redeem Pai Points for branded apparel.  

---

## Open Questions  
- How to structure payouts for referees?  
- Should "Pai Points" and tournament credits be the same currency?  
- How to prevent collusion in volunteer ref systems?  
- Should leagues be regional or global?  