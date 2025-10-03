# Aspect: Tracking Intelligence Engine

*This is a structure document to guide interactive brainstorming sessions. Use this as a framework for collaborative exploration with the user.*

## Context from exploration-initial.md
- Different products require different tracking approaches:
  - Time-based (shampoo, body wash): "This lasts me about X weeks/months"
  - Count-based (dishwasher tablets, supplements): "I use X per day/week"
- Self-learning adjustment mechanism:
  - Tracks when items arrive
  - Learns from actual usage patterns over time
  - Periodically asks users for simple feedback (too soon/too late/just right)
  - Auto-corrects future predictions based on real-world data

## Focus Area
Building the algorithmic core that predicts when products will run out, learns from user behavior, and continuously improves accuracy over time.

## Key Questions to Explore
- **Initial Prediction:** How do we calculate first reorder date from user's initial input?
- **Product Type Detection:** How do we know if a product should use time-based vs count-based tracking?
- **Learning Algorithm:** What ML/statistical approach learns from feedback? Simple adjustment or complex model?
- **Feedback Integration:** When user says "too soon/too late," how much do we adjust? (10%? 20%? Variable?)
- **Confidence Levels:** How do we track prediction confidence? (First order = low confidence, 10th order = high confidence)
- **Edge Cases:** What about seasonal changes, vacations, bulk purchases, household size changes?
- **Manual Overrides:** How do we handle user manually buying something? Reset? Skip cycle?
- **Buffer Strategy:** Should we aim to reorder slightly early (buffer) or try to time it perfectly?
- **Multi-Product Coordination:** Do we coordinate orders to reduce shipping? (Order multiple items together)
- **Data Model:** What data do we track per product subscription? (Created date, usage rate, last order, next order, feedback history, adjustment history)

## Creative Brainstorming Techniques
- **Algorithm Prototyping:** Sketch out calculation formulas on paper
- **Scenario Testing:** Walk through 6 months of a fictional user's shampoo subscription with various feedback
- **Failure Mode Analysis:** What causes wrong predictions? How do we recover?
- **Comparative Analysis:** How do existing subscription services handle this? (Dollar Shave Club, etc.)

## Dependencies
- Related aspects:
  - `user-experience` (feedback collection UI)
  - `product-catalog-management` (product metadata for tracking)
  - `order-management` (triggering orders when threshold reached)
  - `notifications-communication` (alerting users to upcoming orders)
- External requirements: None
- Prerequisites: Understanding of product types and usage patterns

## Success Criteria
- Defined algorithm for initial prediction calculation
- Learning/adjustment mechanism designed
- Data model for tracking subscriptions defined
- Edge case handling strategies documented
- Confidence scoring system outlined

## Initial Context
This is the "brain" of AutoReplenish. Accuracy is critical - ordering too soon wastes money and storage space, ordering too late defeats the purpose. The system must learn quickly but not overreact to outliers.

## Planning Notes
*Space for detailed exploration and planning during brainstorm session*

## Next Steps
- [ ] Define prediction algorithm (time-based)
- [ ] Define prediction algorithm (count-based)
- [ ] Design learning/adjustment mechanism
- [ ] Define subscription data model
- [ ] Plan edge case handling (vacations, manual purchases)
- [ ] Determine reorder buffer strategy
