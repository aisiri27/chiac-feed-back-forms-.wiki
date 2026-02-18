# CHIAC Feedback Forms Wiki

Welcome to the project wiki.

## Quick Links
- [[Project-Overview]]
- [[Architecture]]
- [[Role-Responsibilities]]
- [[Frontend-Setup]]
- [[Analytics-Dashboard]]
- [[Authentication-Plan]]
- [[API-Contract]]
- [[Testing]]
- [[Deployment]]
- [[Troubleshooting]]
# Role Responsibilities

## 1. Frontend Engineer
- Form builder UI
- Submission pages
- Public/Logged-in UI flow

## 2. Backend Engineer
- Events/Forms/Responses APIs
- Validation and business rules
- Access control

## 3. Database Engineer
- MongoDB schema design
- Indexing and query performance
- Aggregation support for analytics

## 4. Auth & Deployment Engineer
- Google/Firebase login flow
- Route protection
- Deployment + env setup

## 5. Analytics & Dashboard Engineer
- Metrics: total responses, average rating, distribution
- Chart rendering and empty states
- Raw response -> chart-ready transformation
# Analytics Dashboard

## Implemented Modules
- `frontend/src/charts/transformers/analyticsTransformers.js`
- `frontend/src/charts/transformers/metricsTransformers.js`
- `frontend/src/charts/config/buildChartConfigs.js`
- `frontend/src/charts/render/renderCharts.js`
- `frontend/src/components/analytics/AnalyticsDashboard.jsx`
- `frontend/src/data/fetchAnalyticsData.js`
- `frontend/src/data/dummyAnalyticsData.js`

## Features
- Metric cards
- Chart rendering via Chart.js
- Empty-state handling
- API-first fetch with dummy fallback
- Auto-refresh polling

## Expected Data Shape
```json
{
  "ratings": [],
  "recommend": [],
  "ratingsPerEvent": {},
  "improvementCategories": {},
  "trendDates": [],
  "avgRatingsTrend": [],
  "responsesPerEvent": {}
}
