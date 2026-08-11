# Challenges

Alongside station control, there's a running list of challenges scattered around town (some tied to
a specific station, some doable anywhere). Completing them earns your team coins.  

<img src="assets/challengeList.png" width="250"/>

**How it works:**
1. Pick an available challenge from the Challenges tab. If it's tied to a station, you need to be
   near that station to start it.  
   <img src="assets/start.png" width="250"/>
2. You can only work on **one challenge at a time**.
3. Once you've actually done the challenge in real life, request approval for it and send your photo/video proof
   to the other team via the in-app chat.  
   <img src="assets/request.png" width="250"/>
4. **The other team has to approve it** — you can't approve your own team's submission. If they
   approve, you get the coin reward. If they reject it, that challenge is closed to you for good
   (though the other team can still attempt it, unless they've also given up on or failed it).
   <img src="assets/approve.png" width="250"/>
5. You can also forfeit a challenge you've started, but doing so means you can't try that one
   again either.

Each challenge can only ever be completed by one team, one time — so once it's done, it's done. If
an action isn't available to you, the app will tell you exactly why (too far away, moving too fast,
another challenge already in progress, etc.) instead of just leaving the button grayed out.


```mermaid
---
title: Challenge States (Team Perspective)
---
stateDiagram-v2
   [*] --> AVAILABLE
   AVAILABLE --> STARTED: Start
   STARTED --> AWAITING_APPROVAL: Request approval
   STARTED --> UNAVAILABLE: Forfeit
   AWAITING_APPROVAL --> COMPLETED: Approve
   AWAITING_APPROVAL --> UNAVAILABLE: Reject
   COMPLETED --> [*]
   UNAVAILABLE --> [*]
```

```mermaid
---
title: Challenge States (Global Perspective)
---
stateDiagram-v2
   [*] --> AVAILABLE
   state if_both <<choice>>
   if_both --> AVAILABLE: One team forfeited/rejected
   if_both --> UNAVAILABLE: Both teams forfeited/rejected
   
   AVAILABLE --> STARTED: Start
   STARTED --> AWAITING_APPROVAL: Request approval
   AWAITING_APPROVAL --> COMPLETED: Approve
   STARTED --> if_both: Forfeit
   AWAITING_APPROVAL --> if_both: Reject
   COMPLETED --> [*]
   UNAVAILABLE --> [*]
```

---
⬅ [Claiming Stations](Claiming-Stations) · ➡ [Chat](Chat)
