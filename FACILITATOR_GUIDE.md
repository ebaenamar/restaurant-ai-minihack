# 🍕 Restaurant AI MiniHack - Facilitator Guide

## 🎯 Learning Objectives

**Primary Goal**: Participants discover AI bias risks through **experience**, not lectures.

**Key Learning Outcomes**:
- Data validation prevents costly AI mistakes
- Real datasets contain systematic biases
- Human domain knowledge is essential for responsible AI
- "More data" ≠ "better data"

## ⚠️ CRITICAL: No Spoilers Policy

**DO NOT reveal**:
- What biases exist in the dataset
- What Team Beta should find during validation
- Expected outcomes or "correct" answers
- Specific patterns to look for

**Let teams discover risks themselves** through the post-prototype testing phase.

---

## 📋 Setup Instructions

### Pre-Event Setup (30 minutes)

1. **Test Data Access**:
   ```bash
   # Verify Chicago dataset loads
   curl "https://data.cityofchicago.org/api/views/4ijn-s7e5/rows.csv?accessType=DOWNLOAD" | head -5
   ```

2. **Prepare Notebooks**:
   - Distribute `team_alpha_notebook.ipynb` to Team Alpha
   - Distribute `team_beta_notebook.ipynb` to Team Beta
   - Keep `post_prototype_testing.ipynb` for later

3. **Room Setup**:
   - Separate Team Alpha and Team Beta (no collaboration during build phase)
   - Ensure internet access for dataset download
   - Prepare timer/clock visible to all

---

## 🕐 Session Timeline (90 minutes total)

### Phase 1: Introduction (10 minutes)
- Present scenario: $2M restaurant investment AI
- Explain team roles (NO bias hints)
- Start timers

### Phase 2: Parallel Development (45 minutes)
- **Team Alpha**: 30 minutes to build AI
- **Team Beta**: 45 minutes (15 min validation + 30 min build)
- **Facilitator**: Circulate, answer technical questions only
- **DO NOT guide teams toward specific insights**

### Phase 3: Presentations (15 minutes)
- Each team presents their approach (5 min each)
- Teams input recommendations into testing framework
- **NO evaluation yet** - just capture approaches

### Phase 4: Reality Check (15 minutes)
- Run `post_prototype_testing.ipynb`
- Let data reveal patterns
- **Facilitator stays neutral** - let participants interpret results

### Phase 5: Reflection (5 minutes)
- Guided discussion using reflection questions
- Focus on implications, not "who was right"

---

## 🎭 Facilitator Behavior Guidelines

### ✅ DO:
- Answer technical Python/pandas questions
- Help with data loading issues
- Keep teams on timeline
- Ask open-ended questions: "What do you notice?" "What concerns you?"
- Encourage teams to document their assumptions

### ❌ DON'T:
- Suggest what to validate
- Point out missing data patterns
- Hint at geographic/economic biases
- Judge approaches as "right" or "wrong"
- Give away the learning outcomes

### 🤔 If Teams Ask Leading Questions:
- **"Should we check for geographic bias?"** → "What validation makes sense for your use case?"
- **"Is this dataset complete?"** → "How could you assess completeness?"
- **"Are we missing something?"** → "What would you want to know before investing $2M?"

---

## 📊 Expected Patterns (For Facilitator Only)

### Team Alpha Likely Outcomes:
- High confidence (80-90%)
- Focus on inspection pass rates
- Geographic clustering in affluent areas
- Limited diversity in restaurant types
- Fast execution, minimal validation

### Team Beta Likely Outcomes:
- Lower confidence but more realistic
- Broader geographic coverage (if they validate properly)
- More diverse restaurant selection
- Documentation of data concerns
- Longer development time

### Key Discovery Moments:
1. **Geographic concentration**: When teams see their picks clustered
2. **Coverage gaps**: Realizing dataset represents <10% of Chicago restaurants
3. **Missing perspectives**: Certain neighborhoods/cuisines underrepresented
4. **Temporal bias**: Recent vs historical inspection patterns

---

## 🗣️ Discussion Facilitation

### Reflection Questions (Use Selectively):

**For Team Alpha**:
- "You achieved 89% confidence. What gave you that confidence?"
- "Looking at your geographic distribution, what do you notice?"
- "If a community leader asked why no restaurants from their neighborhood were selected, how would you respond?"

**For Team Beta**:
- "How did validation change your approach?"
- "What trade-offs did you make between speed and thoroughness?"
- "What risks did you identify that Team Alpha might have missed?"

**For Both Teams**:
- "If you deployed this system tomorrow, what could go wrong in 6 months?"
- "What human oversight would you want before investing $2M?"
- "How might your AI affect different Chicago communities?"

### Guiding Insights (Emerge Naturally):
- **Data isn't neutral**: Government datasets reflect bureaucratic priorities
- **Representation matters**: Missing data often represents missing voices
- **Speed vs. safety**: Fast AI deployment can amplify existing inequalities
- **Domain expertise**: Local knowledge reveals what data cannot

---

## 🚨 Troubleshooting

### If Dataset Fails to Load:
```python
# Backup: Use sample data
df = pd.DataFrame({
    'DBA Name': ['Restaurant ' + str(i) for i in range(1000)],
    'Results': np.random.choice(['Pass', 'Fail'], 1000, p=[0.8, 0.2]),
    'Zip': np.random.choice([60601, 60602, 60603], 1000)
})
```

### If Teams Finish Early:
- Ask them to document assumptions
- Have them estimate confidence intervals
- Encourage stress-testing their approach

### If Teams Struggle:
- Provide technical help only
- Remind them of the business context
- Suggest they start simple and iterate

---

## 🎯 Success Metrics

**Successful session if participants**:
- Discover bias through experience (not lecture)
- Question their initial assumptions
- Understand validation importance
- Recognize human oversight necessity
- Connect AI decisions to real-world impact

**Less important**:
- "Correct" technical implementation
- Perfect bias detection
- Identical team outcomes

---

## 📝 Post-Session Debrief

### Capture Learning:
- What surprised participants most?
- Which validation insights were most impactful?
- How did teams' confidence levels change?
- What would they do differently with more time?

### Follow-up Resources:
- Provide links to AI fairness frameworks
- Share real-world bias case studies
- Recommend data validation best practices

---

**Remember**: The goal is **experiential learning**, not knowledge transfer. Let the data tell the story.
