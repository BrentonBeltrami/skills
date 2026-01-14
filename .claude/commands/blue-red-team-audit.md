---
description: Execute a comprehensive blue/red team audit on implementation plans or code
---

# /blue-red-team-audit - Adversarial Plan Audit

Execute a comprehensive blue/red team audit on the implementation plan or code.

## Usage

```
/blue-red-team-audit
```

### Team Selection Options

By default, both teams run in parallel. You can request single-team mode for focused analysis:

| Mode | Command | Use Case |
|------|---------|----------|
| **Both teams** (default) | `/blue-red-team-audit` | Comprehensive audit, pre-production review |
| **Blue team only** | `/blue-red-team-audit --blue` | Quick feasibility check, validate assumptions |
| **Red team only** | `/blue-red-team-audit --red` | Security focus, attack surface analysis |

**Single-team examples:**
```
/blue-red-team-audit --blue
Validate that our database schema migration is feasible before I present to the team.

/blue-red-team-audit --red
Find security holes in this authentication flow.
```

### When to Use Single-Team Mode

| Scenario | Recommended Mode | Why |
|----------|------------------|-----|
| Pre-production review | Both teams | Comprehensive coverage |
| Quick sanity check | Blue only | Fast validation without attack analysis |
| Security-focused review | Red only | Deep dive on vulnerabilities |
| After fixing P0 issues | Blue only | Verify fixes without re-running full attack |
| Threat modeling | Red only | Focus on attacker perspective |
| Architecture validation | Blue only | Check feasibility and completeness |
| Post-incident review | Red only | Find what was missed |

### Single-Team Behavior

When running single-team mode:
- Only one subagent is spawned (faster execution)
- Synthesis section focuses on that team's findings only
- Report clearly indicates partial audit scope
- Recommendations may be less balanced without opposing perspective

**Important**: Single-team audits are inherently incomplete. Always note in the report:
```
⚠️ Partial Audit: [Blue/Red] team only. For comprehensive coverage, run full audit.
```

## What This Command Does

Spawns two parallel adversarial subagents to audit from defender and attacker perspectives:

**Blue Team (Defender):**
- Validate all stated assumptions actually hold
- Verify the proposed approach is technically feasible
- Check all necessary steps are included
- Identify missing prerequisites

**Red Team (Attacker):**
- Challenge assumptions - what if they're wrong?
- Find edge cases that could break the approach
- Identify unstated requirements
- Discover potential production failures

Both teams run in PARALLEL using the Task tool, then findings are synthesized into a comprehensive audit report with recommendations.

## Pre-Audit Plan Summary Phase

For plans exceeding 10KB, create a structured summary before spawning subagents to reduce context duplication and improve analysis focus.

### When to Summarize

| Plan Size | Recommendation |
|-----------|----------------|
| < 10KB | Skip summary, pass full plan to subagents |
| 10-30KB | Recommended - create summary + key sections |
| 30-50KB | Required - summary essential for quality |
| > 50KB | Out of scope - decompose plan first |

### Summary Structure

Create this summary BEFORE spawning blue/red team subagents:

```markdown
## Plan Summary for Audit

### Overview
- **Plan name**: [title]
- **Type**: [migration/architecture/API design/etc.]
- **Size**: [X KB, Y sections]
- **Primary goal**: [1-2 sentences]

### Key Components
1. [Component A] - [brief description]
2. [Component B] - [brief description]
3. [Component C] - [brief description]

### Critical Sections (for detailed review)
- Section 3.2: Migration logic (highest risk)
- Section 4.1: Rollback strategy (complex dependencies)
- Section 5: Error handling (security implications)

### Stated Assumptions
1. [Assumption from plan]
2. [Assumption from plan]
3. [Assumption from plan]

### Dependencies & Prerequisites
- [External dependency 1]
- [Internal prerequisite 1]
```

### Subagent Context Passing

Pass to BOTH blue and red team subagents:
1. **Plan summary** (always)
2. **Full text of critical sections** (identified in summary)
3. **Reference to full plan** for deep dives if needed

**Subagent prompt template:**
```
PLAN SUMMARY:
[Insert summary]

CRITICAL SECTIONS (full text):
[Insert sections 3.2, 4.1, 5 from example]

FULL PLAN REFERENCE:
The complete plan is available at [location]. Reference it for details beyond the summary, but focus your analysis on the critical sections above.
```

### Trade-offs

| Approach | Pros | Cons |
|----------|------|------|
| **Full plan to subagents** | Complete context, no missed details | Higher token cost, slower, may lose focus |
| **Summary + critical sections** | Focused analysis, lower cost, faster | May miss issues in non-critical sections |
| **Summary only** | Lowest cost, fastest | Insufficient detail for quality audit |

**Recommended**: Summary + critical sections for plans >10KB. This balances thoroughness with efficiency.

### Measuring Quality Impact

After audits using summarization, verify quality wasn't degraded:
- [ ] Findings reference specific plan elements (not just summary)
- [ ] Both teams identified issues in critical sections
- [ ] No obvious gaps in non-summarized sections flagged by user
- [ ] Recommendations are actionable with specific locations

If quality suffers, consider:
1. Expanding critical sections list
2. Reducing plan scope (audit in parts)
3. Falling back to full plan for smaller scope

## Quality Gates for Subagent Outputs

Before synthesizing the final report, validate that each subagent response meets quality standards.

### Minimum Quality Requirements

Each subagent response MUST include:

| Requirement | Blue Team | Red Team |
|-------------|-----------|----------|
| **Minimum length** | 500+ words | 500+ words |
| **Specific findings** | ≥3 concrete items | ≥3 concrete items |
| **Evidence/reasoning** | Each finding justified | Each finding justified |
| **Actionable detail** | References specific parts of plan/code | References specific parts of plan/code |

### Quality Checklist

Before accepting a subagent response, verify:

```
[ ] Response exceeds minimum length (not just padding)
[ ] Findings reference specific elements from the audited material
[ ] Each finding includes reasoning, not just assertions
[ ] Recommendations are concrete and actionable
[ ] Response addresses the team's assigned questions
[ ] No generic boilerplate that could apply to any plan
```

### Red Flags (Low-Quality Indicators)

Reject and re-prompt if the response:
- Is under 300 words total
- Contains only generic advice ("test thoroughly", "consider edge cases")
- Doesn't reference specific elements from the plan/code under review
- Uses vague language without concrete examples
- Simply restates the audit questions without analysis
- Contains filler or padding to meet length requirements

### Feedback Loop Protocol

**If a subagent response fails quality checks:**

1. **First attempt**: Re-invoke the subagent with explicit feedback:
   ```
   Your previous response was insufficient. Specifically:
   - [List what was missing]

   Please provide a more thorough analysis that:
   - References specific sections/code from the material
   - Gives concrete examples for each finding
   - Provides actionable recommendations
   ```

2. **Second attempt**: If still insufficient, note in final report:
   ```
   ⚠️ Audit Limitation: [Blue/Red] team analysis was limited.
   Areas that need additional review: [list specific gaps]
   ```

3. **Never synthesize** from responses that are clearly inadequate—partial findings are worse than acknowledged gaps.

### Quality Examples

**Good finding (specific, actionable):**
> "The migration plan assumes all users have email verification (step 3.2), but the user table shows 12% of accounts created before 2023 have `email_verified=NULL`. These accounts will fail the migration check in `migrate_user()` at line 47."

**Bad finding (generic, vague):**
> "The migration might have issues with some users. Consider testing thoroughly before deploying to production."

## Iterative Reviews & Context Preservation

Support for multiple review cycles on evolving plans/code, preserving context between audits.

### Fresh vs Iterative Mode

| Mode | When to Use | Behavior |
|------|-------------|----------|
| **Fresh** (default) | First audit, major rewrites, new scope | Full analysis, no prior context |
| **Iterative** | Re-reviewing after changes, follow-up audits | References prior findings, focuses on deltas |

### Triggering Each Mode

**Fresh audit** (default):
```
/blue-red-team-audit
```

**Iterative audit** (user specifies prior context):
```
/blue-red-team-audit

This is a follow-up review. Previous audit found:
- [P0] Race condition in migration - ADDRESSED in commit abc123
- [P1] Weekend deployment gap - STILL OPEN
- [P2] Monitoring gaps - PARTIALLY addressed
```

### Context Tracking Structure

When conducting iterative reviews, maintain this context structure:

```markdown
## Prior Audit Context

### Audit History
| Date | Scope | Key Findings |
|------|-------|--------------|
| 2024-01-10 | Initial plan review | 3 P0, 2 P1 issues |
| 2024-01-12 | Post-revision review | 1 P0 resolved, 2 new P2 |

### Finding Status Tracker
| ID | Finding | Status | Resolution |
|----|---------|--------|------------|
| F1 | Race condition in migrate_user() | ✅ Resolved | Added mutex lock (commit abc123) |
| F2 | Weekend deployment gap | 🔄 In Progress | Extended to 48h, needs 72h |
| F3 | Missing monitoring | ⏳ Open | No changes yet |
| F4 | [NEW] Cache invalidation issue | ⏳ Open | Discovered in v2 review |

### Addressed vs Outstanding
- **Resolved**: F1
- **In Progress**: F2
- **Still Open**: F3, F4
```

### Subagent Context Instructions

When spawning subagents for iterative reviews, include prior context in their prompts:

**Blue Team iterative prompt addition:**
```
PRIOR AUDIT CONTEXT:
This is iteration #[N] of the audit. Previous findings:
- RESOLVED: [list resolved items - verify fixes are adequate]
- IN PROGRESS: [list partial fixes - assess if changes are sufficient]
- STILL OPEN: [list open items - check if still valid]

Focus your analysis on:
1. Verifying resolved issues are truly fixed
2. Assessing if in-progress changes are sufficient
3. Confirming open issues are still relevant
4. Discovering NEW issues in changed sections
```

**Red Team iterative prompt addition:**
```
PRIOR AUDIT CONTEXT:
Previous audit identified these risks. The plan has been updated.
- CLAIMED FIXED: [list] - Challenge whether fixes are complete
- PARTIALLY ADDRESSED: [list] - Find remaining gaps
- ACKNOWLEDGED BUT OPEN: [list] - Reassess severity

Focus your analysis on:
1. Poking holes in "fixed" items - are they really fixed?
2. Finding new attack vectors introduced by the changes
3. Identifying if partial fixes created new edge cases
4. Discovering issues in newly added sections
```

### Preventing Redundant Analysis

To avoid re-analyzing unchanged portions:

1. **Scope deltas explicitly**: "Review sections 3.2 and 4.1 which changed since last audit"
2. **Mark unchanged sections**: "Sections 1-2 unchanged - skip unless relevant to new findings"
3. **Reference prior conclusions**: "Blue team previously validated the rollback strategy - focus elsewhere unless changes affect it"

### Iterative Synthesis Additions

Add to the synthesis report for iterative reviews:

```markdown
## Progress Since Last Audit

### Resolution Status
| Previous Finding | Status | Evidence |
|------------------|--------|----------|
| P0: Race condition | ✅ Resolved | Mutex added in auth.py:142 |
| P1: Deployment gap | 🔄 Improved | 48h→72h window, needs testing |
| P2: Monitoring | ❌ Unchanged | No updates to dashboards |

### New Findings This Iteration
[List findings discovered in this review cycle]

### Trend Analysis
- **Improving**: [areas getting better]
- **Stagnant**: [areas with no progress]
- **Regressing**: [areas that got worse or have new issues]
```

## Scope & Limitations

### Intended Use Cases
- **Technical implementation plans**: Architecture designs, migration strategies, API designs
- **Code reviews**: Security audits, performance analysis, refactoring plans
- **System designs**: Infrastructure plans, deployment strategies, scaling approaches

### Plan Size Guidelines
| Size | Recommendation |
|------|----------------|
| **Optimal**: 5-10KB | Best results - focused scope, thorough analysis |
| **Acceptable**: 10-30KB | May require longer processing; consider splitting |
| **Maximum**: 50KB | Hard limit - larger plans should be decomposed |

Plans exceeding 50KB should be split into logical components and audited separately.

### When NOT to Use

This skill is **not designed for**:

1. **Business/Marketing Plans**
   - Go-to-market strategies
   - Financial projections
   - Competitive analysis
   - Marketing campaigns

2. **Non-Technical Documents**
   - Policy documents
   - Legal agreements
   - HR procedures
   - General project management

3. **Extremely Large Codebases**
   - Auditing entire repositories (>50KB scope)
   - Use targeted audits on specific components instead

4. **Real-time or Time-sensitive Reviews**
   - Parallel subagent execution takes time
   - Not suitable for live incident response

### Out-of-Scope Examples

| Request | Why Out of Scope | Alternative |
|---------|------------------|-------------|
| "Audit our Q4 sales strategy" | Business plan, not technical | Use business review processes |
| "Review entire monorepo" | Too large (>50KB) | Audit specific modules individually |
| "Validate marketing copy" | Non-technical content | Use content review tools |
| "Check this 200-page spec" | Exceeds size limit | Decompose into focused sections |

## Synthesis Report Template

After both teams complete their analysis, synthesize findings using this structure:

### 1. Executive Summary
Brief overview (2-3 sentences) of the audit scope and key findings.

### 2. Plan/Code Under Review
- **Scope**: What was audited (file paths, plan sections, components)
- **Context**: Why this audit was requested

### 3. Blue Team Findings (Defender Perspective)

#### Validated Strengths
- Assumptions that hold true with evidence
- Approach feasibility confirmations
- Well-designed components

#### Identified Gaps
- Missing prerequisites or dependencies
- Incomplete steps in the approach
- Unstated but necessary requirements

### 4. Red Team Findings (Attacker Perspective)

#### Challenged Assumptions
- Assumptions that may not hold under certain conditions
- Edge cases that could invalidate the approach

#### Discovered Risks
- Potential production failure modes
- Edge cases that could break the implementation
- Security or reliability concerns

### 5. Synthesis & Recommendations

#### Convergent Findings
Areas where both teams agree (high confidence issues).

#### Divergent Findings
Areas of disagreement or different perspectives requiring human judgment.

#### Prioritized Recommendations
| Priority | Issue | Recommendation | Risk if Ignored |
|----------|-------|----------------|-----------------|
| P0 | [Critical blockers] | [Action] | [Consequence] |
| P1 | [Important issues] | [Action] | [Consequence] |
| P2 | [Improvements] | [Action] | [Consequence] |

### 6. Audit Limitations
What was NOT covered or could not be verified (scope boundaries, time constraints, missing context).

---

## Example Output

```markdown
# Blue/Red Team Audit: Authentication Refactor Plan

## Executive Summary
Audited the proposed JWT-to-session authentication migration plan. Blue team validated core approach feasibility; Red team identified critical edge cases around token expiration during migration.

## Plan Under Review
- **Scope**: auth-migration-plan.md, sections 1-4
- **Context**: Pre-implementation review before sprint planning

## Blue Team Findings

### Validated Strengths
- Database schema migration approach is sound
- Rollback strategy covers main failure scenarios
- Dependency order is correct

### Identified Gaps
- Missing: Redis session store capacity planning
- Step 3 assumes existing user tokens are valid (not verified)

## Red Team Findings

### Challenged Assumptions
- "All users will re-authenticate within 24h" - weekend deployments could see 48h+ gaps
- Token blacklist may exceed memory limits at scale

### Discovered Risks
- Race condition: user authenticating during migration window gets invalid session
- No monitoring for dual-auth period anomalies

## Synthesis & Recommendations

### Convergent Findings
Both teams agree the core migration approach is viable but needs refinement for the transition period.

### Prioritized Recommendations
| Priority | Issue | Recommendation | Risk if Ignored |
|----------|-------|----------------|-----------------|
| P0 | Migration race condition | Add mutex lock during user migration | Auth failures during deploy |
| P1 | Weekend deployment gap | Extend dual-auth window to 72h | Locked-out users |
| P2 | Monitoring gaps | Add dashboard for dual-auth metrics | Blind to issues |

## Audit Limitations
- Did not review actual code implementation
- Load testing scenarios not modeled
- Third-party OAuth flows not covered
```
