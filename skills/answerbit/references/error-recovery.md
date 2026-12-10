# Error Handling & Recovery

## 1. Ambiguous Names (`ambiguous`)

- Brands, groups, tags, competitors, and prompts accept names or aliases. When the server returns multiple candidates, **never guess**.
- Present the candidates with distinguishing context (such as brand `note`) and ask the user to choose, or retry with the exact `handle` if the user already specified it unambiguously.

## 2. Empty Results, No Samples, and Truncation

- **`filter` matches 0 prompts**: Tools return empty results with the full `applied_scope`. Suggest relaxing `filter` (e.g., check `prompt_status` or overly narrow cross-field AND conditions).
- **`status="no_sample"`**: Means zero collected answers exist for that window/platform. **Never report as `0%`**; suggest widening `date_range` or switching platforms.
- **Truncated responses**: When `has_more=true`, `products_truncated=true`, or `meta.warnings` appears, state clearly that results are partial and offer to paginate or switch to a paginated list tool.

## 3. Expired Pagination Cursors

- Reuse `next_cursor` verbatim with the exact same `limit`, `scope`, and `filter`.
- If a cursor expires or becomes invalid after changing parameters, inform the user and restart from page 1 (omit `cursor`).

## 4. Write Confirmation & State Errors

| State / Error | Required action |
| --- | --- |
| `state="needs_input"` | Follow up on the returned candidates, conflicts, or missing fields; **do not commit** |
| URL conflict (`create_tracked_article`) | Show conflicting URLs and existing articles; ask whether to drop conflicts, switch to text import, or cancel |
| No enabled monitoring models (`create_prompts`) | Tell the user to enable at least one monitoring model on the brand in the Answerbit console first |
| `confirmation_token` expired / consumed / conflict | Inform the user the preview expired, **re-run `prepare`**, and request fresh confirmation |
| User cancels | Do not call `commit`; confirm clearly that no data was modified |

## 5. Auth, Subscription, Permissions & Response Size

- **Unauthorized / token expired (`401`)**: Ask the user to re-authenticate via OAuth.
- **Expired or missing workspace subscription**: Inform the user that the workspace lacks an active plan, guide them to renew in the Answerbit console or switch to an active workspace, and **do not retry silently**.
- **Forbidden / cross-workspace access (`403`)**: If the token is bound to a single workspace and the user requests another workspace, instruct them to reconnect and select the target workspace. If `geo:write` or brand edit permissions are missing, advise re-authorizing or contacting a workspace admin — **never retry or attempt workarounds**.
- **Oversized page response**: Reduce `page.limit`, or omit `include=["answer"]` in `get_prompt_answers` and inspect specific records via `get_prompt_answer_detail`.
