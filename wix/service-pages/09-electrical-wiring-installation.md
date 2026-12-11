# Electrical Wiring Installation: Wix Build Sheet

Build this page by duplicating the **Electrical Panel Upgrade** page (see
`01-electrical-panel-upgrade.md`, last section), then replace the content
strip by strip with the copy below. The layout, sizes and colours don't change.

## Page settings

| Setting | Value |
|---|---|
| Page name | Electrical Wiring Installation |
| Show in menu | **No** (people reach it from the Electrical Installation Services page and the homepage) |
| URL slug (SEO basics) | `electrical-wiring-installation`, so the address is `/electrical-wiring-installation` |
| Title tag | Electrical Wiring Installation in Yardley, PA \| Remodels in Bucks County |
| Meta description | Electrical wiring installation in Yardley, PA for remodels, additions and new rooms. New circuits, outlets and lighting wired to code, permits included. |
| Let search engines index this page | On |
| Social share image | `kitchen-shirt-back.jpg` |

## Strip 1: Hero

| Element | Copy |
|---|---|
| Breadcrumb | Home / Electrical Installation Services / Electrical Wiring Installation (link "Home" → Home page; "Electrical Installation Services" → Electrical Installation Services page; the last part is plain text) |
| Label | ELECTRICAL INSTALLATION SERVICES |
| H1 | Electrical Wiring Installation in Yardley, PA |
| Intro | Remodeling a room, adding space or opening up walls? That's the best time to get the wiring right. We install new wiring for remodels, additions and conversions around Yardley, planned around how you'll actually use the space. |
| Buttons | Get a free estimate · Call 215-906-4634 |
| Trust line | Licensed & insured · Only electrical, 40+ years · Free written estimates |
| Form | Copied from the homepage (title "Request a Free Estimate" is plain bold text, not a heading) |

## Strip 2: Why us band

Already there from the duplicate. Nothing changes.

## Strip 3: Article

**Photo:** `site/assets/img/jobs/kitchen-shirt-back.jpg`  
**Alt text:** Joe Huck Electric electrician wiring a kitchen backsplash

**Signs box**

- **H2:** When You Need New Wiring
- Bulleted list:

> - You're remodeling a kitchen, bath or living area and the walls are open
> - You're adding a room, a sunroom or a second story
> - You're converting an attic, garage or basement to living space
> - The room needs more outlets, better lighting or its own circuits
> - Previous owners added wiring that doesn't look right

**Section 1**

- **H2:** Planning the Layout
- Paragraph:

> Before we pull a single wire, we walk the space with you. We'll place outlets where furniture, TVs and desks will actually go, put switches at the doors you'll use, plan lighting in layers, and think about what you might add later, like a wall-mounted TV, a charging station or smart controls. Code sets minimums for outlet spacing and protection; we treat those as a starting point.


**Section 2**

- **H2:** How We Install It
- Paragraph:

> With walls open, we run new circuits from the panel, set boxes at the right heights and install cable neatly through the framing with protection where it's required. New circuits in living areas get arc-fault protection, and outlets in kitchens, baths, laundry areas, garages and outdoors get ground-fault protection. We schedule the rough-in inspection before insulation and drywall go up, then return after the finish work to install devices and fixtures and test everything.

- Paragraph:

> When walls are finished, we can often fish new wiring through from the attic or basement with small access holes. For finishing a lower level or building new, our basement wiring page covers the details. Appliances and equipment that need their own circuit are covered under dedicated circuit installation.

- Links in this section:
  - Link **"basement wiring"** → Basement Wiring page
  - Link **"dedicated circuit installation"** → Dedicated Circuit Installation page

**Section 3**

- **H2:** What Affects the Cost
- Paragraph:

> The number of circuits, outlets and fixtures, whether walls are open or finished, and your panel's available capacity all drive the price. If your panel is full, we'll tell you up front and include a subpanel or panel upgrade in the estimate as an option.

- Links in this section:
  - Link **"subpanel"** → Electrical Subpanel Installation page

**Section 4**

- **H2:** Wiring Older Walls
- Paragraph:

> Older homes present their own challenges: plaster and lath, fire blocking between floors and past renovations that left surprises in the walls. We plan routes around these and use the right tools to fish cable through finished walls, so you get new circuits without opening every room. Where we have to cut, we keep openings small and clean.


**Section 5**

- **H2:** Wiring Installation Around Yardley
- Paragraph:

> We wire remodels and additions across Newtown and Doylestown, and attic and basement conversions in Langhorne.

- Links in this section:
  - Link **"Newtown"** → Newtown page
  - Link **"Doylestown"** → Doylestown page
  - Link **"Langhorne"** → Langhorne page

## Strip 4: Related services

| Element | Copy | Links to |
|---|---|---|
| Label | RELATED | |
| Heading (H2) | Related Services | |
| Card: title (H3) | Basement Wiring | |
| Card: text | Complete electrical for finished basements: circuits, outlets, recessed lighting, AFCI and GFCI protection, smoke alarms, sump pump circuits and a subpanel if your main panel is full. | |
| Card: link | Learn more → | Basement Wiring page |
| Card: title (H3) | Dedicated Circuit Installation | |
| Card: text | Give appliances and equipment their own circuit so they stop tripping breakers: microwaves, refrigerators, freezers, sump pumps, space heaters, home offices, gym equipment and 240-volt tools. | |
| Card: link | Learn more → | Dedicated Circuit Installation page |
| Card: title (H3) | Switch & Outlet Installation | |
| Card: text | Add outlets where you need them and replace worn, loose, cracked or warm switches and outlets. We install USB and tamper-resistant outlets and fix the loose connections behind flickering switches. | |
| Card: link | Learn more → | Switch & Outlet Installation page |
| Button | See all 23 installation services | Electrical Installation Services page |

## Strip 5: How a job works

Already there from the duplicate. Nothing changes.

## Strip 6: Questions

| Element | Copy |
|---|---|
| Label | QUESTIONS |
| Heading (H2) | Good to Know |
| Intro | Still have a question? Call 215-906-4634. You'll talk to an electrician, not a call center. (link the number to phone `+12159064634`) |

- **H3:** When should the electrician start on a remodel?

> After framing and before insulation and drywall. We rough in, pass inspection, then come back for trim-out after the finish work.

- **H3:** Can you work with my contractor?

> Yes. We coordinate with general contractors and cabinet and drywall crews to keep the project on schedule.

- **H3:** Does new wiring need a permit?

> New circuits and most new wiring do. We pull the permit and schedule the inspections.

## Structured data (SEO)

Page ⋯ → **SEO basics → Advanced SEO → Structured data markup → Add new markup**, and paste this. It tells Google what the service is, where the page sits, and its questions and answers.

```json
{
 "@context": "https://schema.org",
 "@graph": [
  {
   "@type": "Service",
   "name": "Electrical Wiring Installation",
   "serviceType": "Electrical Wiring Installation",
   "description": "New wiring for remodels, additions, attic and basement conversions: circuits, outlets, switches and lighting planned around how you'll use the space, installed to code and inspected.",
   "provider": {
    "@id": "https://www.joehuckelectric.com/#business"
   },
   "areaServed": [
    {
     "@type": "City",
     "name": "Yardley, PA"
    },
    {
     "@type": "City",
     "name": "Newtown, PA"
    },
    {
     "@type": "City",
     "name": "Washington Crossing, PA"
    },
    {
     "@type": "City",
     "name": "New Hope, PA"
    },
    {
     "@type": "City",
     "name": "Langhorne, PA"
    },
    {
     "@type": "City",
     "name": "Levittown, PA"
    },
    {
     "@type": "City",
     "name": "Fairless Hills, PA"
    },
    {
     "@type": "City",
     "name": "Morrisville, PA"
    },
    {
     "@type": "City",
     "name": "Bristol, PA"
    },
    {
     "@type": "City",
     "name": "Bensalem, PA"
    },
    {
     "@type": "City",
     "name": "Feasterville, PA"
    },
    {
     "@type": "City",
     "name": "Warminster, PA"
    },
    {
     "@type": "City",
     "name": "Doylestown, PA"
    },
    {
     "@type": "City",
     "name": "Southampton, PA"
    },
    {
     "@type": "City",
     "name": "Richboro, PA"
    },
    {
     "@type": "City",
     "name": "Warrington, PA"
    },
    {
     "@type": "City",
     "name": "Chalfont, PA"
    },
    {
     "@type": "City",
     "name": "Buckingham, PA"
    },
    {
     "@type": "AdministrativeArea",
     "name": "Bucks County, PA"
    }
   ],
   "url": "https://www.joehuckelectric.com/electrical-wiring-installation"
  },
  {
   "@type": "BreadcrumbList",
   "itemListElement": [
    {
     "@type": "ListItem",
     "position": 1,
     "name": "Home",
     "item": "https://www.joehuckelectric.com/"
    },
    {
     "@type": "ListItem",
     "position": 2,
     "name": "Electrical Installation Services",
     "item": "https://www.joehuckelectric.com/electrical-installation-services"
    },
    {
     "@type": "ListItem",
     "position": 3,
     "name": "Electrical Wiring Installation",
     "item": "https://www.joehuckelectric.com/electrical-wiring-installation"
    }
   ]
  },
  {
   "@type": "FAQPage",
   "mainEntity": [
    {
     "@type": "Question",
     "name": "When should the electrician start on a remodel?",
     "acceptedAnswer": {
      "@type": "Answer",
      "text": "After framing and before insulation and drywall. We rough in, pass inspection, then come back for trim-out after the finish work."
     }
    },
    {
     "@type": "Question",
     "name": "Can you work with my contractor?",
     "acceptedAnswer": {
      "@type": "Answer",
      "text": "Yes. We coordinate with general contractors and cabinet and drywall crews to keep the project on schedule."
     }
    },
    {
     "@type": "Question",
     "name": "Does new wiring need a permit?",
     "acceptedAnswer": {
      "@type": "Answer",
      "text": "New circuits and most new wiring do. We pull the permit and schedule the inspections."
     }
    }
   ]
  }
 ]
}
```

