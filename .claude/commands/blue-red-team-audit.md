---
description: Execute a comprehensive blue/red team audit on implementation plans or code
---

# /blue-red-team-audit - Adversarial Plan Audit

Execute a comprehensive blue/red team audit on the implementation plan or code.

## Usage

```
/blue-red-team-audit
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
