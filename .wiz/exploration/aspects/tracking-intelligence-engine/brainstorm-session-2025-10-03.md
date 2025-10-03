# Tracking Intelligence Engine - Brainstorm Session
**Date:** 2025-10-03
**Focus:** Building the algorithmic core that predicts product usage and continuously learns from user behavior

---

## Key Decisions

### Core Model: Fixed Delivery Day + Quantity Optimization

**Fundamental approach:**
- Users set a **fixed delivery day** (e.g., "1st of every month")
- Users add products and specify **how long each product should last** (e.g., "3 months")
- System calculates appropriate **quantities** to deliver on that fixed schedule
- System **learns and adjusts quantities** over time based on feedback

**Example:**
- User sets delivery day: 1st of every month
- Adds shampoo: "This lasts me 3 months"
- System delivers: 1 bottle every 3 months (on the 1st)
- After feedback, adjusts: 1.5 bottles every 3 months, or changes to 2-month interval with 1 bottle

### Initial Setup: User Input

**When adding a product, user provides:**
- Product selection (from catalog)
- Duration: "This product lasts me X months"

**System calculates:**
- Initial quantity (typically 1 unit)
- Delivery interval based on duration
- First delivery date aligned to user's fixed delivery day

**Example flow:**
1. User: "I want Head & Shoulders 400ml shampoo"
2. User: "This lasts me 3 months"
3. System: "Got it! We'll deliver 1 bottle every 3 months on your delivery day (1st of the month)"

### Learning Algorithm: Adaptive Quantity & Interval Adjustment

**Feedback Collection: Proactive Check-ins**
- **Timing:** 1 week before scheduled delivery
- **Question:** "How's your [product] supply?"
- **Response options:**
  - "I have about 75% left"
  - "I have about 50% left"
  - "I have about 25% left"
  - "I ran out 2 weeks ago"
  - "I ran out yesterday"
  - "I have plenty (skip this order)"

**Adjustment Strategy: Intelligent Optimization**

System decides whether to adjust **quantity** or **interval** based on:
1. **Optimization priority:** Fewer deliveries preferred (adjust quantity when possible)
2. **Practical constraints:** Keep intervals to whole months when feasible
3. **Product availability:** If quantity can't be fractional, adjust interval instead

**Adjustment calculation:**
- Calculate actual usage rate from feedback
- Compare to expected usage rate
- Adjust quantity or interval to match actual usage
- Round to practical values (whole bottles, whole months)

**Example scenarios:**

**Scenario 1: User consuming faster than expected**
- Set interval: 3 months (1 bottle)
- Feedback: "Ran out 2 weeks ago" (used in 2.5 months instead of 3)
- Adjustment: Increase to 1.2 bottles every 3 months, OR change to 1 bottle every 2.5 months (rounded to 2-3 months)
- System chooses: 1 bottle every 2 months (simpler, aligns to delivery day)

**Scenario 2: User consuming slower than expected**
- Set interval: 2 months (1 bottle)
- Feedback: "I have 50% left" (using half as much)
- Adjustment: Reduce to 0.5 bottles every 2 months, OR change to 1 bottle every 4 months
- System chooses: 1 bottle every 4 months (avoids fractional bottles)

**Scenario 3: User has excess supply**
- Feedback: "I have plenty (skip this order)"
- Action: Skip this delivery cycle, resume on next scheduled date
- Learning: Track skip patterns, may suggest interval adjustment after multiple skips

### Manual Overrides: Skip/Pause Control

**User has full control:**
- Skip next delivery (no questions asked)
- Pause subscription temporarily (vacation mode)
- Resume at any time

**System behavior:**
- Skips don't affect learning algorithm (treated as one-time events)
- Pauses freeze the schedule entirely
- Resume continues from where it left off

**No manual purchase tracking:**
- System doesn't need to know why user skips
- Feedback mechanism will capture any supply changes naturally

### Buffer Strategy: 1-Week Pre-Order Check-in

**Timeline:**
- **7 days before delivery:** Send check-in notification
- **User responds:** Provides feedback on supply level
- **System adjusts:** Calculates any needed changes
- **Order placed:** Final order processed in time for delivery date

**Why 1 week:**
- Enough time for user to respond
- Enough time to process changes before order
- Close enough that user knows their actual supply status

### Multi-Product Coordination: Fixed Delivery Day

**All products aligned to one delivery day:**
- User sets account-level delivery day (e.g., "1st of every month")
- All product subscriptions sync to that day
- Different products have different quantities/intervals, but same delivery day

**How it works:**

**Example setup:**
- Delivery day: 1st of every month
- Shampoo: Lasts 3 months → deliver every 3 months (1 bottle on Jan 1, Apr 1, Jul 1, Oct 1)
- Toothpaste: Lasts 2 months → deliver every 2 months (1 tube on Jan 1, Mar 1, May 1, Jul 1, Sep 1, Nov 1)
- Protein powder: Lasts 1 month → deliver every month (1 container on 1st of every month)

**Benefits:**
- Single predictable delivery date per month (or per cycle)
- Consolidated shipments when products align
- Simpler for users to manage

**Quantity optimization:**
- System adjusts quantities to fit the fixed schedule
- If user feedback suggests different usage, system optimizes quantity to maintain delivery day alignment

---

## Technical Architecture

### Data Model: Product Subscription

Each product subscription tracks:
```
{
  productId: string
  userId: string
  deliveryDay: number (1-31, aligned to account delivery day)
  intervalMonths: number (how often to deliver: 1, 2, 3, etc.)
  quantity: number (how many units per delivery)

  // Learning data
  expectedDurationDays: number (initial: X months * 30)
  actualUsageHistory: [
    {
      deliveryDate: date
      feedbackDate: date
      remainingPercent: number (0-100)
      actualDurationDays: number (calculated from feedback)
    }
  ]

  // Scheduling
  nextDeliveryDate: date
  lastDeliveryDate: date
  checkInDate: date (nextDeliveryDate - 7 days)

  // Status
  status: "active" | "paused" | "skipped_once"
  confidenceScore: number (0-100, increases with more feedback cycles)
}
```

### Prediction Algorithm: Usage Rate Calculation

**Initial prediction (no feedback yet):**
```
expectedUsageRate = quantity / (intervalMonths * 30 days)
nextDeliveryDate = lastDeliveryDate + (intervalMonths * 30 days)
checkInDate = nextDeliveryDate - 7 days
```

**After feedback:**
```
actualUsageRate = quantity / actualDurationDays (from feedback)
usageRateDelta = actualUsageRate - expectedUsageRate

if (usageRateDelta > threshold):
  // User consuming faster or slower than expected

  // Option 1: Adjust quantity (preferred)
  newQuantity = quantity * (actualUsageRate / expectedUsageRate)
  if (newQuantity is practical - whole units or simple fractions):
    update quantity, keep interval

  // Option 2: Adjust interval (fallback)
  else:
    newInterval = intervalMonths * (expectedUsageRate / actualUsageRate)
    round to whole months
    update interval, keep quantity

// Update expected rate for next cycle
expectedUsageRate = weighted average of historical usage rates
confidenceScore += 10 (cap at 100)
```

### Confidence Scoring

**Purpose:** Track prediction reliability
- **0-30:** Low confidence (first 1-3 orders, use conservative adjustments)
- **30-70:** Medium confidence (4-7 orders, moderate adjustments)
- **70-100:** High confidence (8+ orders, aggressive optimization)

**Usage:**
- Low confidence: Adjust by max 20% per cycle
- Medium confidence: Adjust by max 40% per cycle
- High confidence: Adjust by max 60% per cycle

### Edge Cases Handled

1. **Manual purchases outside system:**
   - User can skip delivery (no explanation needed)
   - Feedback mechanism will capture any supply level changes
   - System adjusts naturally on next cycle

2. **Vacations/travel:**
   - User pauses subscription
   - System freezes schedule
   - Resume continues from where it left off (no learning disruption)

3. **Household size changes:**
   - Detected via feedback (sudden usage rate increase/decrease)
   - System adapts automatically through normal learning cycle
   - May take 2-3 cycles to fully stabilize

4. **Seasonal variations:**
   - Tracked in usage history
   - System learns patterns over multiple years
   - Adjusts expectations based on historical seasonal data

5. **Product size changes:**
   - If user switches from 400ml → 750ml bottle
   - System treats as new subscription (resets learning)
   - User provides new duration estimate

---

## Integration Points

### Dependencies:
- **product-catalog-management:** Need product metadata (size, unit type) for quantity calculations
- **user-experience:** Check-in notification UI, feedback collection forms
- **order-management:** Trigger orders when delivery date arrives
- **notifications-communication:** Send check-in reminders 7 days before delivery

### Provides to other aspects:
- Next delivery dates for all active subscriptions
- Quantity requirements for order placement
- User consumption patterns (for future analytics/insights)

---

## Open Questions & Future Enhancements

### For MVP:
- **Threshold for triggering adjustments:** What % variance requires an adjustment? (10%? 20%?)
- **Minimum interval:** Should we limit to monthly minimum, or allow every 2 weeks?
- **Maximum quantity:** Cap at X units per delivery to avoid huge boxes?
- **First-time onboarding:** Should we suggest duration based on product type? ("Most users order shampoo every 2-3 months")

### Future enhancements:
- **Product recommendations:** "Most people who order X also order Y"
- **Usage insights:** Show user their consumption trends over time
- **Seasonal adjustments:** Proactively suggest winter vs summer usage changes
- **Household profiles:** Support multiple usage patterns (kids vs adults)
- **Smart bundles:** Suggest related products that align with existing delivery schedule

---

## Success Criteria

- ✅ User provides simple duration input ("lasts me X months")
- ✅ Fixed delivery day with quantity optimization
- ✅ Proactive check-in 1 week before delivery
- ✅ Rich feedback options (% remaining or run-out timing)
- ✅ Intelligent adjustment algorithm (quantity vs interval)
- ✅ Manual skip/pause control
- ✅ Multi-product coordination via fixed delivery day
- ✅ Confidence scoring for learning reliability
- ✅ Edge case handling (manual purchases, vacations, etc.)

---

## Example User Journey

**Month 0: Setup**
- User sets delivery day: 1st of every month
- Adds shampoo: "This lasts me 3 months"
- System: "First delivery April 1st (1 bottle)"

**March 25: First check-in**
- Notification: "Your shampoo delivery is scheduled for April 1st. How's your supply?"
- User: "I have about 25% left"
- System: "Perfect! Your shampoo will arrive on April 1st as scheduled."

**April 1: First delivery arrives**

**June 25: Second check-in**
- Notification: "Your shampoo delivery is scheduled for July 1st. How's your supply?"
- User: "I ran out 2 weeks ago"
- System calculates: Used in 2.5 months instead of 3 months (16% faster)
- System adjusts: Change interval to 2 months (1 bottle every 2 months)
- Response: "Got it! We'll adjust your delivery to every 2 months instead. Next delivery: September 1st (skipping July 1st since you're already out)"

**August 25: Third check-in**
- Notification: "Your shampoo delivery is scheduled for September 1st. How's your supply?"
- User: "I have about 50% left"
- System calculates: On track for 2-month interval
- Response: "Perfect timing! Your shampoo will arrive on September 1st as scheduled."

**Over time:**
- System confidence increases
- Adjustments become more precise
- User rarely needs to think about reordering
