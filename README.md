# Newco Login Mockups

Interactive HTML mockups for the LAZ + ExploreLearning unified login experience.

## 🎯 Phase 1 Goals

✅ No login changes to EL or LAZ  
✅ Newco landing page with brand and "one place to start"  
✅ Account linking: users connect EL ↔ LAZ accounts once  
✅ Shared navigation ("bundle bar") shows available products  
✅ Support unified user view (linked IDs, subscriptions, recent activity)  
✅ Pendo cross-product analytics  

## 📱 Mockups

### Option A: Card-Based Landing Page
- Clean entry point with large product cards for LAZ and EL
- SSO provider tiles (Clever, ClassLink, Google, Canvas)
- Simulates the redirect flow where users choose their product first
- Post-login account linking messaging
- Minimal, marketing-focused design

**[View Demo](https://mkouba10.github.io/newco-mockups/mockup_option_a_landing.html)**

### Option B: Unified Dashboard with Session Awareness
- Bundle bar showing all products with linked/unlinked status
- Session awareness - shows which products you're logged into
- Account linking CTA prominently displayed
- Unified dashboard with product widgets showing subscriptions
- Recent activity feed across products
- Interactive linking flow with modal
- Demonstrates hand-off token concept for seamless navigation

**[View Demo](https://mkouba10.github.io/newco-mockups/mockup_option_b_unified.html)**

## 🚀 Live Demos

Visit the live mockups at: **https://mkouba10.github.io/newco-mockups/**

## 💡 Key Features Implemented

- **No auth changes**: Redirects to existing LAZ/EL login systems
- **Account linking**: Self-service UI for connecting accounts
- **Bundle bar**: Cross-product navigation concept
- **Session broker**: Visual representation of unified session awareness
- **Hand-off tokens**: Seamless navigation between products
- **SSO support**: Clever, ClassLink, Google, Canvas tiles
- **Responsive design**: Mobile and desktop friendly

## 🛠️ Technical Approach

These mockups demonstrate the "lipstick version" approach:
- Minimal backend changes
- Leverages existing authentication systems
- Post-auth federation for session awareness
- Optional hand-off tokens for frictionless navigation

## 📋 Implementation Strategy

1. **Link & Deep-Link** (Option A approach)
   - Users authenticate in each product as they do today
   - Bundle bar deep-links them across products
   - Short-lived hand-off tokens reduce re-authentication

2. **Session Broker** (Option B enhancement)
   - Light session broker on my.newco.com
   - Records authentication state across products
   - Bundle bar reflects session awareness
   - Unified dashboard shows all subscriptions

## 🎨 Design Elements

- **Cambium Learning branding**: Gradient purple theme
- **Product-specific colors**: 
  - LAZ: Orange (#FF6B35)
  - EL: Green (#4CAF50)
- **Modern UI**: Card-based design, smooth animations
- **Accessibility**: High contrast, keyboard navigation support

## 📊 Analytics Opportunities

- Linking completion rate
- Cross-product navigation usage
- Drop-off points in linking flow
- % of users with overlapping subscriptions
- Session duration across products

## 🔐 Security Considerations

- Hand-off tokens: 30-60s expiry, single-use, nonce replay prevention
- Account linking: Re-authentication required before linking
- Data minimization: Only store principal IDs, no passwords
- HTTPS only, strict audience validation

## 📝 Notes

These are interactive prototypes for demonstration purposes. In production:
- Redirects would go to actual product login pages
- Account linking would persist to database
- Hand-off tokens would be cryptographically signed JWTs
- Bundle bar would integrate with real session management

---

**Created**: December 2024  
**For**: Phase 1 Newco Integration Planning
