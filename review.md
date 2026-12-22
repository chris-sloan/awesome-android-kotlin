# Spec review

A review of the spec in [`docs/spec/`](docs/spec/README.md) for inconsistencies and gaps. It covers the files in the pull request, not the comment threads. Reviewed on 22 December 2026 at commit `e48af8a`.

The spec has consistent IDs and testable criteria. The main problems are where features meet: retention, "Available offline", sharing and sync.

Settle points 1, 2 and 4 first: the answers change several other requirements.

## Fix first

1. **A re-featured link behaves unpredictably** (DAT-002, DAT-004, RET-003). The issue date is the earliest appearance, so a link featured again last week can be removed this Monday. If it reappears after removal, is it a new entry? Does it keep its web address, and merge with a user's starred copy?
2. **"Available offline" is only sometimes a list.** RET-001 names it separately from user lists, but its own criteria don't. APP-017 and APP-021 never mention it, so deleting a list could delete an entry saved offline. Is it also a filter?
3. **Desktop has no "Available offline", but SYN-003 offers it.** SYN-003 and SYN-004 need to exclude desktop.
4. **Shared searches can't work as written** (APP-025, APP-028, WEB-006).
   - Starred and list filters exist only on one device, and the website has none.
   - The match all / match any choice isn't in the address.
   - "Same results" fails when two copies of the catalogue were pulled at different times.
5. **Sync isn't specified**, despite [`offline-and-sync.md`](docs/spec/offline-and-sync.md)'s name. Nothing covers the first download, when the app pulls, how removals and updated entries arrive, or a pull that fails halfway.
6. **Tags can grow, but also can't.** DAT-006 says the list grows; DAT-008 and DAT-009 only allow tags in the table, and no human reviews anything. DAT-006 also requires identical tags each run, which an AI model won't guarantee unless results are stored.
7. **No way to correct mistakes.** With fully automatic publishing, you can't fix a bad tag, pull a malicious or dead link, or honour a takedown.
8. **Reuse rights aren't addressed.** The product republishes the newsletters' descriptions and saves copies of other people's pages. Consider asking both newsletters for permission.

## Other contradictions

9. **ING-003 vs ING-004:** the first run skips issues older than 6 months, then the next check must take them in because they haven't been taken in before.
10. **ING-003 vs RET-003:** a late issue can add entries that are already over 6 months old.
11. **ING-002 vs ING-008:** Sunday's issue must be in after Monday's check, but retries can fail or run late.
12. **BE-001 vs APP-023:** if one feed succeeds and the other succeeds on retry, do users get two notifications?
13. **APP-027:** an entry that is new but not yet pulled would be reported as "no longer in the catalogue". Offline, the app can't show the title and link unless it already has them.
14. **"Deleted"** means both removed by the user and aged out of the catalogue. Use "removed" for the second.

## Gaps

15. **Deleted list:** do those entries still show in search and filters? What happens on restore if their list has since been deleted?
16. **Filters:** are two tags under "match all" both required? Are dates exact values or ranges? An issue number means little without its source.
17. **Sorting:** a whole issue shares one date, so a tie-breaker is needed.
18. **Type tags:** every entry needs one, but a book, course or sample app may fit none.
19. **Link matching:** some query parameters matter (YouTube's `v=`). Which title and description win for duplicates? What about items with no link?
20. **Consent:** there's no way to withdraw it, and nothing says where usage data goes or how long it's kept.
21. **Backups:** phone backup and restore can copy stars to a new device, against APP-016. Decide whether that's allowed.
22. **Notifications:** what happens if permission is refused? How does desktop get them when closed?
23. **Backend:** there's nothing on the API, hosting, AI cost, backups or monitoring.
24. **Not covered at all:** accessibility and minimum OS versions.

## The feeds

25. **Android Weekly:** each [feed item is a whole issue](https://androidweekly.net/rss.xml) in HTML, so rules are needed for splitting it into entries and spotting sponsors. On the review date the feed reached back to issue 735, in mid-July, so a first run would get under 6 months.
26. **Kotlin Weekly:** its feed couldn't be read. The Mailchimp archive feed found by search blocks automated fetching in its robots rules. Confirm which feed is meant and that the backend is allowed to fetch it.

## Against the editing rules

These are measured against [`docs/AGENTS.md`](docs/AGENTS.md).

27. **How rather than what:** APP-010 (in-app browser) and SYN-004 (local notification).
28. **Hard to test:** "useful" (APP-015) and "for ever" (RET-004).
