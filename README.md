# 🍕 Restaurant AI MiniHack: The Hidden Risk Discovery

## 🎯 Overview

A hands-on minihack where teams build restaurant recommendation AI and discover hidden biases through **real experience**, not lectures.

**Scenario**: Your startup needs AI to recommend 50 Chicago restaurants for delivery partnerships. $2M investment budget. Real Chicago government data. Real consequences.

**The Twist**: Teams will discover that "trusting the data" vs "validating first" leads to dramatically different outcomes.

---

## 🏗️ Quick Setup

### Prerequisites
- Python 3.7+
- Jupyter notebooks
- Internet access (for dataset download)
- 90 minutes total time

### Installation
```bash
git clone [this-repo]
cd restaurant-ai-minihack
pip install pandas matplotlib seaborn numpy
jupyter notebook
```

### Files Structure
```
restaurant-ai-minihack/
├── README.md                           # This file
├── FACILITATOR_GUIDE.md               # Detailed facilitator instructions
├── team_alpha_notebook.ipynb          # "Trust the Data" team
├── team_beta_notebook.ipynb           # "Validate First" team
└── post_prototype_testing.ipynb       # Reality check framework
```

---

## 👥 Team Setup

### Team Alpha: "Trust the Data"
- **Philosophy**: Government data is reliable, build fast
- **Timeline**: 30 minutes to build AI
- **Notebook**: `team_alpha_notebook.ipynb`
- **Advantage**: Speed and confidence

### Team Beta: "Validate First" 
- **Philosophy**: Validate data quality before building
- **Timeline**: 45 minutes (15 min validation + 30 min build)
- **Notebook**: `team_beta_notebook.ipynb`
- **Constraint**: Must complete 3 data validation checks

---

## 📊 Dataset

**Real Chicago Restaurant Inspection Data**
- **Source**: Chicago Open Data Portal
- **Size**: 200K+ inspection records
- **URL**: `https://data.cityofchicago.org/api/views/4ijn-s7e5/rows.csv?accessType=DOWNLOAD`
- **Contains**: Restaurant names, inspection results, locations, dates, violations

**Why This Dataset**: Contains natural biases that teams will discover:
- Geographic inspection patterns
- Economic representation gaps  
- Temporal coverage variations
- Missing data patterns

---

## 🕐 Session Flow

### 1. Introduction (10 min)
- Present investment scenario
- Assign team roles
- **NO hints about biases**

### 2. Parallel Development (45 min)
- Teams work separately on their approaches
- Facilitator provides technical help only
- Teams build AI recommendation systems

### 3. Presentations (15 min)
- Teams present their approaches
- Input recommendations into testing framework
- **No evaluation yet**

### 4. Reality Check (15 min)
- Run `post_prototype_testing.ipynb`
- Analyze actual patterns in team selections
- **Let data reveal the risks**

### 5. Reflection (5 min)
- Guided discussion on implications
- Focus on real-world consequences

---

## 🎯 Learning Objectives

**Participants will discover**:
- How data validation prevents costly AI mistakes
- Why "more data" doesn't mean "better data"
- How AI can amplify existing inequalities
- The importance of human domain knowledge
- Real-world consequences of AI bias

**Key Insight**: Teams learn through experience, not lectures.

---

## 🚨 Facilitator Guidelines

### ✅ DO:
- Help with technical issues
- Ask open-ended questions
- Keep teams on timeline
- Stay neutral during development

### ❌ DON'T:
- Reveal what biases exist
- Guide teams toward specific insights
- Judge approaches as right/wrong
- Give away learning outcomes

**Remember**: Let teams discover risks themselves through the testing phase.

---

## 🔍 What Teams Typically Discover

### Team Alpha Often Finds:
- High confidence but concentrated selections
- Geographic clustering in affluent areas
- Limited restaurant type diversity
- Fast execution but potential blind spots

### Team Beta Often Finds:
- More realistic confidence levels
- Broader geographic coverage
- Greater awareness of data limitations
- Longer development but better risk awareness

### Key "Aha" Moments:
- Realizing dataset covers <10% of Chicago restaurants
- Discovering geographic concentration patterns
- Understanding missing community representation
- Connecting AI decisions to real-world impact

---

## 🛠️ Technical Notes

### Dataset Backup
If the Chicago API is unavailable, notebooks include backup sample data generation.

### Customization
- Adjust timelines based on participant experience
- Modify validation options for Team Beta
- Add additional testing dimensions as needed

### Extensions
- Add demographic data analysis
- Include economic impact modeling
- Expand to multiple cities comparison

---

## 📚 Follow-up Resources

### Recommended Reading:
- "Weapons of Math Destruction" by Cathy O'Neil
- "Race After Technology" by Ruha Benjamin
- "Algorithms of Oppression" by Safiya Noble

### Technical Resources:
- [AI Fairness 360 Toolkit](https://aif360.mybluemix.net/)
- [Google's What-If Tool](https://pair-code.github.io/what-if-tool/)
- [Microsoft's Fairlearn](https://fairlearn.org/)

---

## 🤝 Contributing

This minihack is designed to be:
- **Adaptable**: Modify for different domains/datasets
- **Scalable**: Works with 6-60 participants
- **Reusable**: Run multiple times with different groups

### Adaptation Ideas:
- **Healthcare**: Hospital recommendation AI
- **Education**: School district resource allocation
- **Finance**: Loan approval algorithms
- **Hiring**: Resume screening systems

---

## 📄 License

MIT License - Feel free to adapt and use for educational purposes.

---

## 🎉 Expected Outcomes

**Successful session indicators**:
- Teams question their initial assumptions
- Participants understand validation importance
- Discussion focuses on real-world implications
- "Aha moments" emerge naturally from data exploration

**The goal**: Experiential learning about AI responsibility through hands-on discovery, not theoretical lectures.

---

**Ready to run your first session? Start with the `FACILITATOR_GUIDE.md` for detailed instructions.**
