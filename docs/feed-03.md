# PROJECT: UZHAVAR URAVU
## Complete Tamil Nadu Geographic Master Data and Location-Based Service Discovery

Act as a senior data architect, GIS engineer, government data integration specialist and React/FastAPI developer.

Implement a complete, accurate and searchable Tamil Nadu geographic location master for the existing Uzhavar Uravu application.

The objective is to allow farmers to select their exact district, taluk, village panchayat, village or habitation when registering, publishing posts, requesting services, finding providers, listing agricultural products and searching for nearby opportunities.

**This is a full data integration task. Do not create a few sample dropdowns and report the feature as completed.**

## 1. AUDIT THE EXISTING APPLICATION

Repository: `kiru6006/farmer-connect`

Inspect:

- Existing district and location master files.
- `apps/web/src/data/`
- `apps/web/src/features/`
- `apps/web/src/store/`
- `apps/web/src/types/`
- Existing farmer profile and registration forms.
- Uzhavar Exchange.
- Produce listing and buyer search.
- Shared Transport.
- Employment and service requests.
- Legal Services.
- Expert and nursery directories.
- Backend database models and API endpoints.
- Existing location filters and search components.

Identify all places where district, taluk, village, panchayat or location information is currently hardcoded.

Replace incomplete or duplicated location masters with a common geographic master.

Preserve all existing application functionality.

## 2. COVER ALL 38 TAMIL NADU DISTRICTS

Load the complete current district list from official Tamil Nadu government sources.

Use the following 38 districts as the initial validation reference. Verify the current official names and spellings before importing.

1. Ariyalur
2. Chengalpattu
3. Chennai
4. Coimbatore
5. Cuddalore
6. Dharmapuri
7. Dindigul
8. Erode
9. Kallakurichi
10. Kancheepuram
11. Kanniyakumari
12. Karur
13. Krishnagiri
14. Madurai
15. Mayiladuthurai
16. Nagapattinam
17. Namakkal
18. Nilgiris
19. Perambalur
20. Pudukkottai
21. Ramanathapuram
22. Ranipet
23. Salem
24. Sivaganga
25. Tenkasi
26. Thanjavur
27. Theni
28. Thoothukudi
29. Tiruchirappalli
30. Tirunelveli
31. Tirupathur
32. Tiruppur
33. Tiruvallur
34. Tiruvannamalai
35. Tiruvarur
36. Vellore
37. Viluppuram
38. Virudhunagar

Store both English and Tamil names.

Support alternative spellings and common transliterations.

Do not create duplicate districts because of spelling variations.

## 3. IMPORT THE COMPLETE TALUK MASTER

Import every currently valid revenue taluk under its correct district.

Use official sources in this priority order:

1. Tamil Nadu Revenue Administration and district collector websites.
2. Official TNPSC district and taluk directory.
3. Other relevant Tamil Nadu government administrative records.

For every taluk, store:

- Unique internal ID.
- Official name in English.
- Official name in Tamil.
- District ID.
- Revenue division ID, where available.
- Official code, where available.
- Status: Active / Inactive.
- Source.
- Last verified date.

Include all taluks, not only Dharmapuri and Krishnagiri.

Do not assume a fixed number of taluks. Calculate the actual imported count and compare it with the latest official records.

## 4. IMPORT THE COMPLETE VILLAGE PANCHAYAT MASTER

This is a critical requirement.

Import the complete list of Village Panchayats across all Tamil Nadu districts.

Use:

- Tamil Nadu Rural Development and Panchayat Raj Department official databases.
- Tamil Nadu State Finance Commission official rural local body datasets.
- Ministry of Panchayati Raj Local Government Directory (LGD).

Where available, use the official LGD codes.

For each Village Panchayat, store:

- Unique internal ID.
- Official LGD code.
- Village Panchayat name in English.
- Village Panchayat name in Tamil.
- District ID.
- Development Block ID.
- Status: Active / Inactive.
- Source dataset.
- Effective date or last verified date.

Do not manually create a partial list.

Do not use outdated or incomplete Census 2011 data as the current panchayat master.

If official sources provide Excel or PDF files, download and parse the actual files. Preserve source references and import records.

## 5. INCLUDE DEVELOPMENT BLOCKS AND HABITATIONS

A complete rural location directory must also include:

### Development Blocks

Import all current development blocks under their correct districts.

### Habitations

Where official data is available, import all habitations associated with their respective Village Panchayats.

Store:

- Habitation name in English.
- Habitation name in Tamil.
- Village Panchayat ID.
- Development Block ID.
- District ID.
- Official code, if available.
- Active status.

This is important because farmers often identify their location by a small village or habitation name rather than the formal panchayat name.

## 6. IMPORTANT: MAINTAIN TWO SEPARATE GEOGRAPHIC HIERARCHIES

Do not incorrectly place Taluk and Village Panchayat into one direct parent-child hierarchy.

Tamil Nadu has two different administrative structures.

### A. Revenue Administration

```text
Tamil Nadu
  └── District
       └── Revenue Division
            └── Taluk
                 └── Firka
                      └── Revenue Village
```

### B. Rural Local Government

```text
Tamil Nadu
  └── District
       └── Development Block
            └── Village Panchayat
                 └── Habitation
```

Maintain a mapping between the two structures wherever official mapping data is available.

A revenue village and a village panchayat are not necessarily the same entity.

A taluk and a development block are not necessarily equivalent.

Do not force a one-to-one relationship.

Use official location codes and validated mapping tables to connect these structures.

If a reliable cross-reference is unavailable, retain the separate records and allow users to select their location independently.

## 7. SUPPORT URBAN LOCAL BODIES SEPARATELY

Farmers and service providers may also live or operate in urban areas.

Import the relevant urban local body directory separately:

- Municipal Corporations.
- Municipalities.
- Town Panchayats.
- Wards.

Use official Tamil Nadu government and LGD sources.

Do not classify an urban municipality or town panchayat as a rural Village Panchayat.

The location selector should identify whether the selected location is:

- Rural.
- Urban.

## 8. CREATE A CENTRAL LOCATION MASTER

Create a reusable geographic master instead of maintaining separate location arrays in different features.

Suggested entities:

```text
District
  ├── RevenueDivision
  ├── Taluk
  │    ├── Firka
  │    └── RevenueVillage
  │
  ├── DevelopmentBlock
  │    └── VillagePanchayat
  │         └── Habitation
  │
  └── UrbanLocalBody
       └── Ward
```

Create separate mapping tables for relationships between revenue and local-government areas.

Suggested database tables:

- `geo_districts`
- `geo_revenue_divisions`
- `geo_taluks`
- `geo_firkas`
- `geo_revenue_villages`
- `geo_development_blocks`
- `geo_village_panchayats`
- `geo_habitations`
- `geo_urban_local_bodies`
- `geo_wards`
- `geo_location_mappings`
- `geo_location_aliases`
- `geo_data_sources`
- `geo_import_history`

Use UUID or stable internal IDs.

Preserve official government codes separately.

Add appropriate foreign keys and indexes.

Use PostgreSQL and PostGIS where available.

## 9. BILINGUAL LOCATION SEARCH

Every location must support:

- English name.
- Tamil name.
- Common spelling variations.
- Tamil transliteration.
- Search aliases.

Example:

A farmer may search for:

- Dharmapuri
- தருமபுரி
- Dharmapuri District

All should return the same district record.

Likewise, support common spelling variations in village and panchayat names.

Implement:

- Case-insensitive search.
- Tamil Unicode search.
- Partial matching.
- Typo-tolerant matching where practical.
- Alias matching.
- Autocomplete.
- Duplicate-result prevention.

Always return the official canonical name in the selected record.

Do not create separate location records for spelling variants.

## 10. REUSABLE LOCATION SELECTOR

Build one reusable component:

`LocationSelector`

It must support configurable selection modes.

### Rural location selection

```text
District
  ↓
Development Block
  ↓
Village Panchayat
  ↓
Habitation
```

### Revenue location selection

```text
District
  ↓
Revenue Division
  ↓
Taluk
  ↓
Firka
  ↓
Revenue Village
```

### Flexible service location selection

Allow users to search by:

- District.
- Taluk.
- Development Block.
- Village Panchayat.
- Habitation.
- Revenue Village.
- Urban local body.
- Ward.

Do not require farmers to fill in every field.

For example, a farmer may know only the district and village name. The application should still help identify the correct location.

When a user selects a panchayat, automatically identify its district and development block.

When a user selects a taluk, automatically identify its district.

Do not infer a taluk from a panchayat unless a validated official mapping exists.

Provide a clear location summary before saving.

## 11. INTEGRATE LOCATION SEARCH ACROSS THE ENTIRE APPLICATION

The new geographic master must be used everywhere.

Update the following modules:

| Application area | Location integration |
|---|---|
| Farmer Registration | District, taluk, panchayat and habitation |
| Farmer Profile | Saved primary location and additional farm locations |
| Feed | Nearby and location-based posts |
| Produce Listings | Produce availability location |
| Buyer Requests | Buyer location and preferred sourcing area |
| Market | District, taluk and local search |
| Shared Transport | Pickup, destination and route |
| Employment | Job location and worker location |
| Machinery Rental | Equipment location and service coverage |
| Veterinary Services | Doctor location and farm visit coverage |
| Agricultural Experts | Expert location and service coverage |
| Seeds and Nurseries | Provider and nursery location |
| Legal Services | Farmer location and relevant jurisdiction |
| Communities | District, block, panchayat and village groups |
| Farmer Directory | Search by district, taluk and panchayat |
| FPO Directory | FPO operating locations |
| Grievances | Relevant district and administrative location |
| Government Schemes | Geographic eligibility filters where applicable |
| Service Requests | Requester's location and required service area |

Do not maintain independent district or village lists in these modules.

All modules must consume the central location master.

## 12. IMPROVE SERVICE DISCOVERY USING LOCATION

Location accuracy must directly improve service discovery.

Example:

A farmer from Nallampalli wants a tractor.

The farmer should be able to search:

`Tractor Rental`

The results should be prioritised as:

1. Same habitation or village.
2. Same village panchayat.
3. Nearby panchayats.
4. Same taluk.
5. Nearby taluks.
6. Same district.
7. Other districts, if the provider serves them.

Allow users to expand the search radius.

Do not assume a provider serves only the panchayat where they are registered.

Each service provider must be able to define:

- Registered location.
- Service locations.
- Districts served.
- Taluks served.
- Panchayats served.
- Maximum service distance.
- Farm visit availability.
- Transport availability.

## 13. GPS AND MAP-BASED LOCATION

Where users grant permission, support GPS-based location identification.

Allow farmers to:

- Detect current location.
- Select a location manually.
- Search for their village.
- Place a map pin.
- Save multiple farm locations.

Do not make GPS permission compulsory.

Do not publish exact farm coordinates or private addresses publicly.

Show approximate public location by default.

Share exact pickup or farm-visit location only with authorised users and with consent.

If GPS coordinates fall outside the selected administrative location, flag the mismatch and ask the user to confirm.

Do not silently overwrite a manually selected location.

## 14. SERVICE SEARCH FILTERS

Add consistent location filters to all relevant search pages.

Example:

```text
Find Services

Service: Tractor Rental

Location:
District: Dharmapuri
Taluk: Nallampalli
Panchayat: [Select Panchayat]
Habitation: [Optional]

Search radius:
[5 km] [10 km] [25 km] [50 km] [District]

[Search Services]
```

The taluk and panchayat fields must use the correct separate administrative masters.

Do not hardcode this example as the only supported location.

Use the actual selected location and validated mappings.

## 15. DATA IMPORT AND VALIDATION PROCESS

Build a repeatable data import process.

Suggested structure:

```text
apps/api/
  data/
    geographic/
      source/
      processed/
      validation/
      reports/

  scripts/
    import_districts.py
    import_taluks.py
    import_blocks.py
    import_panchayats.py
    import_habitations.py
    import_urban_bodies.py
    validate_geo_master.py
```

Adapt the structure to the existing repository.

Import process:

1. Identify the latest official source files.
2. Download the source files.
3. Record source name and retrieval date.
4. Parse Excel, CSV or PDF datasets.
5. Normalize English and Tamil names.
6. Preserve official codes.
7. Detect duplicates.
8. Validate district relationships.
9. Validate taluk relationships.
10. Validate block and panchayat relationships.
11. Validate habitation relationships.
12. Identify missing or inactive records.
13. Generate an import report.
14. Import validated records into the database.
15. Generate frontend-compatible data or APIs.

Never silently discard records that fail validation.

Keep rejected records in a validation report for review.

Do not invent missing codes, names or parent relationships.

## 16. DATA SOURCE AND PROVENANCE

Use these official sources:

1. Tamil Nadu Rural Development and Panchayat Raj Department, including its official Databases section.
2. Tamil Nadu State Finance Commission official downloads for rural local bodies and urban local bodies.
3. Ministry of Panchayati Raj Local Government Directory (LGD).
4. Tamil Nadu Revenue Administration and district collector websites.
5. TNPSC official District/Taluks directory.
6. Tamil Nadu District Portals.

Prefer current administrative datasets over old statistical publications.

For every imported dataset, record:

- Source department.
- Source document or dataset name.
- Source file reference.
- Retrieval date.
- Effective date, if available.
- Version.
- Import date.
- Validation status.

Clearly distinguish official records from manually corrected or pending records.

Do not describe a dataset as current if its effective date cannot be verified.

## 17. DATA UPDATE AND ADMINISTRATION

Create an authorised geographic data management workflow.

Administrators should be able to:

- View total districts.
- View taluks by district.
- View blocks by district.
- View village panchayats by district.
- View habitations by panchayat.
- Identify missing mappings.
- Identify duplicate names.
- View inactive locations.
- Import updated official datasets.
- Review changes before publishing.
- View import history.
- Roll back an incorrect import.

Never allow ordinary farmers to modify official geographic master records.

Support future district, taluk, block and panchayat reorganisation without breaking historical farmer posts or service records.

Keep historical location references stable.

## 18. PERFORMANCE REQUIREMENTS

The complete Tamil Nadu location master must be usable on low-cost mobile phones and slow internet connections.

Implement:

- Indexed database search.
- Server-side pagination where appropriate.
- Search debouncing.
- Lazy loading of large location lists.
- Cached district and taluk masters.
- Efficient autocomplete.
- Minimal network requests.
- Offline access to commonly used location masters where practical.

Do not load thousands of panchayat and habitation records into every dropdown at initial page load.

Load dependent records only when required.

## 19. ACCEPTANCE TESTS

The implementation is complete only when the following tests pass:

1. All current Tamil Nadu districts are available in English and Tamil.
2. All current taluks are imported and mapped to the correct districts.
3. All current development blocks are imported.
4. All current Village Panchayats are imported and mapped to the correct blocks.
5. Habitations are imported wherever official data is available.
6. Revenue villages are stored separately from Village Panchayats.
7. Revenue taluks are stored separately from development blocks.
8. Urban local bodies are not incorrectly classified as Village Panchayats.
9. Official codes are preserved wherever available.
10. Tamil and English search return the same canonical location.
11. Spelling variations do not create duplicate records.
12. Selecting a panchayat returns the correct district and block.
13. Service searches return relevant nearby providers.
14. Farmers can search without knowing every administrative level.
15. All existing modules use the central geographic master.
16. Existing farmer profiles and records remain accessible.
17. GPS is optional.
18. Exact farm locations are not exposed publicly.
19. Import validation identifies duplicate and missing records.
20. The application works at 360px mobile width.

## 20. FINAL DATA COMPLETENESS REPORT

After importing the actual data, produce a report with:

| Geographic Entity | Expected / Official Count | Imported Count | Tamil Names Available | English Names Available | Official Codes Available | Validation |
|---|---:|---:|---:|---:|---:|---|
| Districts | | | | | | |
| Revenue Divisions | | | | | | |
| Taluks | | | | | | |
| Firkas | | | | | | |
| Revenue Villages | | | | | | |
| Development Blocks | | | | | | |
| Village Panchayats | | | | | | |
| Habitations | | | | | | |
| Municipal Corporations | | | | | | |
| Municipalities | | | | | | |
| Town Panchayats | | | | | | |
| Urban Wards | | | | | | |

Do not invent expected counts.

Use the latest verified official source for each entity. If sources disagree, document the difference and identify which source was used.

Also report:

- Districts with missing taluks.
- Districts with missing blocks.
- Blocks with missing panchayats.
- Panchayats with missing habitation mappings.
- Duplicate names.
- Missing Tamil translations.
- Missing official codes.
- Records awaiting verification.
- Source datasets that could not be obtained.

**Do not mark the geographic master as fully complete if any district's official taluk or panchayat data is missing.**

---

# FINAL IMPLEMENTATION OBJECTIVE

A farmer anywhere in Tamil Nadu should be able to select or search their actual location without guessing.

A farmer should be able to find:

- Nearby agricultural machinery.
- Veterinary doctors.
- Agricultural experts.
- Farm labour.
- Seeds and nurseries.
- Produce buyers.
- Transport providers.
- Legal assistance.
- Government support.
- Other farmers in the same locality.

The geographic master must become a shared foundation for the entire Uzhavar Uravu application.

**Accuracy of location data is more important than the number of dropdowns. Use official records, preserve administrative distinctions, and make every location searchable in Tamil and English.** 

# Objective: Redesign the Create Post Experience

Redesign the **Create Post** experience in Uzhavar Uravu as a clean, modern popup/modal composer. When a farmer clicks "Create Post" or any post creation action, open a dedicated popup where they can enter information, format text, add photos or videos, review the post, and publish it.

The objective is to make every post visually clear, informative, and easy to understand. Farmers should be able to identify what is being offered, what is needed, the quantity, price, location, and contact action without reading a long paragraph.

## 1. First Audit the Existing Implementation

Before making changes:

1. Inspect the existing Feed, Create Post, Uzhavar Exchange, Employment, Services, Transport, Community, and My Posts modules.
2. Identify existing post types, data models, forms, validation rules, stores, APIs, and media upload components.
3. Reuse existing functionality wherever possible.
4. Do not create duplicate post models or separate publishing workflows.
5. Preserve existing routes, authentication, permissions, and business logic.
6. Do not remove or break existing features.

Implement the redesign within the current application architecture.

## 2. Popup-Based Create Post Interface

When the farmer clicks any of the following actions, open the same reusable popup with the relevant post type selected:

- Create Post
- I Have Produce
- I Need Products
- I Offer a Service
- I Need a Service
- Find Workers
- Transport Available
- Need Transport
- Ask an Expert
- Community Post

### Popup Layout

Design a responsive modal with:

**Header**
- Title: Create a Post
- Selected post category
- Short instruction explaining what information is needed
- Close button

**Main content**
- Post type selector
- Dynamic form fields based on the selected category
- Rich text editor
- Image and video upload
- Location selector
- Preview section

**Footer**
- Save as Draft
- Preview Post
- Publish Post

On desktop, use a spacious modal with a two-column layout where appropriate. On mobile, use a full-screen composer with clear navigation and large controls.

Do not make the popup excessively tall or overcrowded. Use logical sections, collapsible advanced details, and clear visual grouping.

## 3. Post Type Selection

At the top of the popup, provide visually clear category cards.

Each card should contain an icon, category name, and short description.

| Category | Purpose |
|---|---|
| Sell Produce | Advertise crops and agricultural produce |
| Buy Products | Request agricultural products |
| Sell Farm Products | Sell seeds, plants, livestock or farm-related products |
| Offer a Service | Advertise machinery, veterinary, irrigation or other services |
| Need a Service | Request help or professional services |
| Employment | Find workers or advertise job opportunities |
| Transport | Offer vehicle capacity or request transportation |
| Ask an Expert | Ask an agricultural or technical question |
| Community | Share updates, discussions or collective activities |

When a farmer selects a category, dynamically display only the relevant fields.

Do not show every field for every post type.

## 4. Rich Text Editor for Better Clarity

Provide a simple, farmer-friendly text editor.

The editor should support:

- Bold text
- Italic text
- Bullet lists
- Numbered lists
- Line breaks and paragraphs
- Highlight important information
- Add links where relevant
- Undo and redo
- Character count

Provide simple formatting controls with visible labels or tooltips.

### Description Guidance

Do not leave farmers with a completely empty text box.

Show category-specific placeholder guidance.

Examples:

**Sell Produce**
"Describe your crop quality, harvest date, quantity, packaging and other important details."

**Need Transport**
"Describe what needs to be transported, pickup area, destination and preferred date."

**Need Farm Workers**
"Describe the type of work, number of workers, work duration, daily wage and location."

**Ask an Expert**
"Describe your problem, crop stage, symptoms and what help you need."

Include optional quick-insert templates to help farmers write structured descriptions.

The editor must preserve line breaks and formatting when displaying the published post.

## 5. Dynamic Details Based on Post Category

Create category-specific forms.

### A. Sell Produce

Required or conditionally required fields:

- Crop or produce name
- Variety
- Quantity available
- Unit: kg, quintal, tonne, bags or other
- Expected price
- Price unit
- Harvest date
- Quality or grade
- Organic or conventional, with verification status where applicable
- Packaging details
- Availability date
- Negotiable price option
- Minimum order quantity
- Pickup or delivery availability
- Location

Allow farmers to add multiple produce items when relevant.

### B. Buy Products

- Product required
- Quantity required
- Preferred brand or variety
- Expected price or budget
- Required date
- Delivery or pickup preference
- Location
- Additional requirements

### C. Offer a Service

- Service category
- Service name
- Description
- Equipment or expertise available
- Service price or pricing method
- Availability
- Operating area
- Booking requirements
- Contact preference

### D. Need a Service

- Service category
- Description of the requirement
- Required date
- Duration
- Budget, if known
- Required qualifications or equipment
- Location
- Urgency

### E. Employment

- Job title
- Work category
- Number of workers
- Required skills
- Daily wage or salary
- Work duration
- Working hours
- Food or accommodation availability
- Start date
- Location
- Employer contact preference

### F. Transport

For transport providers:
- Vehicle type
- Load capacity
- Available capacity
- Vehicle availability date
- Service route
- Pickup area
- Destination coverage
- Price or pricing method
- Contact details

For transport requests:
- Produce or goods type
- Quantity and weight
- Pickup location
- Destination
- Required date
- Vehicle preference
- Loading and unloading requirements
- Budget, if known

### G. Ask an Expert

- Subject category
- Crop or livestock type
- Problem description
- Symptoms or observations
- Date the issue started
- Relevant images
- Location
- Preferred response method

### H. Community Post

- Post title, optional
- Description
- Community or group
- Images or video
- Relevant location
- Discussion topic

## 6. Photo and Video Upload

Create a visually clear media upload section.

Allow farmers to:

- Upload multiple photos.
- Upload supported video formats.
- Take a photo using a mobile camera where supported.
- Preview uploaded images.
- Remove or reorder media.
- Add a short caption to each image.
- See upload progress and file-size limits.

Display a clear upload area:

"Add Photos or Videos"

Support drag-and-drop on desktop and file selection on mobile.

Do not display broken image placeholders or pretend that uploads succeeded when they have failed.

Validate file types, file sizes, and upload errors. Reuse the existing media storage and upload services.

## 7. Location Selection

Integrate the existing Tamil Nadu geographic master.

Allow users to select:

- District
- Taluk
- Development Block or Urban Local Body, where relevant
- Village Panchayat or Ward
- Village or locality

Support Tamil and English search.

Use the existing geographic master and canonical IDs. Do not introduce a separate location list.

GPS-based location detection should be optional and require user permission.

Do not publicly expose exact farm GPS coordinates. Show approximate location by default.

## 8. Live Post Preview

Provide a preview before publishing.

The preview must resemble the actual feed card.

Show:

- Farmer name and profile image
- Approximate location
- Post category
- Post title
- Formatted description
- Uploaded images or video
- Quantity and price, where relevant
- Availability or required date
- Important specifications
- Relevant action button

Examples of action buttons:

- Contact Seller
- Send Enquiry
- Request Service
- Apply for Job
- Request Transport
- Respond to Request
- Ask a Question

Preview must update immediately when the user edits the form.

Do not display irrelevant fields in the preview.

## 9. Post Quality and Validation

Before publishing, validate:

- Required fields
- Quantity and unit
- Price and price unit
- Date formats
- Location completeness where required
- Media upload status
- Description length
- Contact and privacy settings

Provide clear inline error messages.

Do not make farmers search for errors after clicking Publish.

If important information is missing, highlight the exact field and explain what needs to be corrected.

Avoid unnecessary mandatory fields. A simple community post should not require the same details as a produce sale.

## 10. Save Draft and Edit Existing Posts

Support:

- Save as Draft
- Continue Editing
- Preview Draft
- Publish Draft
- Edit Published Post
- Delete Post with confirmation

Use the existing My Posts functionality and post storage.

If a farmer closes the popup accidentally, warn them about unsaved changes.

Where technically feasible, preserve the draft automatically during the session.

## 11. Tamil and English Support

The composer must support both Tamil and English.

Requirements:

- Tamil text input
- English text input
- Mixed Tamil-English descriptions
- Proper Unicode rendering
- Tamil labels and category names
- Tamil text in preview and published feed
- Mobile keyboard compatibility

Do not automatically translate or modify the farmer's original description without permission.

## 12. Farmer-Friendly UX

Design for farmers with different levels of digital literacy.

- Large buttons and readable text.
- Clear labels instead of icon-only controls.
- Minimal typing wherever possible.
- Dropdowns and searchable selectors.
- Useful examples and templates.
- Logical field order.
- Clear required and optional labels.
- Mobile-first layout.
- Accessible keyboard navigation.
- Screen-reader labels.

Where voice input is supported, allow farmers to dictate descriptions in Tamil or English.

If voice input is added, provide a way to review and correct the transcribed text before publishing.

## 13. Feed Integration

After successful publishing:

1. Close the composer.
2. Show a clear publication confirmation.
3. Refresh the feed without requiring a full page reload.
4. Display the new post at the top of the appropriate feed.
5. Update My Posts.
6. Trigger relevant notifications using existing notification services.
7. Preserve the selected feed filters where possible.

Do not publish duplicate posts when users click Publish more than once.

## 14. Visual Design Requirements

Use the existing Uzhavar Uravu visual identity.

- Light background.
- Green and earthy accent colours.
- Clean white cards.
- Subtle borders and shadows.
- Clear typography.
- Consistent spacing.
- Large touch-friendly controls.
- Consistent Lucide icons.

Avoid:
- Dense forms.
- Excessive text.
- Too many colours.
- Unnecessary animations.
- Tiny buttons.
- Long scrolling forms without section grouping.
- Decorative elements that distract from the task.

The composer should feel like a modern social media publishing experience, but its fields and workflow must be designed for real agricultural transactions.

## 15. Technical Implementation

- Reuse existing React and TypeScript architecture.
- Build a reusable `CreatePostModal` component.
- Use a reusable rich text editor component.
- Use category-based form configuration and validation.
- Reuse existing post models, stores, APIs and media services.
- Maintain existing authentication and role-based access.
- Keep form state isolated until the user saves or publishes.
- Avoid unnecessary global state changes.
- Ensure published content is safely rendered. Do not allow unsafe HTML or scripts.
- Preserve existing post data and backward compatibility.
- Do not introduce new dependencies unless necessary.

Suggested component structure, subject to the existing repository architecture:

```text
CreatePostModal/
├── CreatePostModal.tsx
├── PostTypeSelector.tsx
├── PostDetailsForm.tsx
├── RichTextEditor.tsx
├── MediaUploader.tsx
├── LocationSelector.tsx
├── PostPreview.tsx
├── PostComposerFooter.tsx
└── forms/
    ├── ProduceForm.tsx
    ├── ProductRequestForm.tsx
    ├── ServiceForm.tsx
    ├── EmploymentForm.tsx
    ├── TransportForm.tsx
    ├── ExpertQuestionForm.tsx
    └── CommunityForm.tsx
```

Do not blindly create this exact structure if equivalent components already exist. Reuse and extend existing components.

## 16. Testing and Acceptance Criteria

Test the complete workflow for every post category.

| Test | Expected Result |
|---|---|
| Open Create Post | Popup opens correctly |
| Select post category | Relevant form fields appear |
| Switch categories | Irrelevant fields are removed safely |
| Format description | Formatting appears correctly in preview and feed |
| Upload images | Images preview and upload successfully |
| Upload video | Supported video displays correctly |
| Select location | Correct geographic master values are saved |
| Tamil description | Tamil text displays correctly |
| Preview post | Preview matches published feed card |
| Save draft | Draft appears under My Posts |
| Publish post | Post appears in the feed |
| Edit post | Existing data is loaded correctly |
| Validation failure | Exact fields show useful errors |
| Double-click Publish | No duplicate post is created |
| Mobile layout | Composer works on mobile screens |
| Close with unsaved changes | User receives a warning |

## 17. Final Implementation Report

After implementation, provide:

1. Existing components reused.
2. New components created.
3. Existing components modified.
4. Post categories supported.
5. Rich text and media capabilities implemented.
6. API and database changes, if any.
7. Validation and testing results.
8. Features completed, partially completed, and pending.
9. Any known limitations.

Do not mark a feature as complete if it is only a visual placeholder.

## Final Objective

Make creating a post as simple as selecting a category, entering the important details, adding photos, reviewing the preview, and publishing.

Every post must communicate its purpose clearly.

A buyer should quickly understand what is available. A seller should clearly communicate what they offer. A farmer requesting help should make the requirement easy to understand.

Build one reusable, reliable publishing experience across the entire Uzhavar Uravu application. Preserve all existing functionality.