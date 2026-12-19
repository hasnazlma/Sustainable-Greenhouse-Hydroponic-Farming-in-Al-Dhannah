# Sustainable-Greenhouse-Hydroponic-Farming-in-Al-Dhannah
# Dhannah Grow: From Salty Soil to Fresh Harvest

A smart hydroponic greenhouse tool that helps farmers and businesses in Al Dhannah grow fresh food, controlled from a phone with AI support.

**Track:** Environment, Tatweer Hackathon

## The problem

**Place:** Al Dhannah City, Al Dhafra Region, UAE
**Group:** Farmers, agribusinesses and new growers in Al Dhannah

Al Dhannah has just one farm, so nearly all vegetables and fruit sold here are imported over long distances. That means higher prices, more transport emissions and a food supply that one disruption can cut off.

Growing more locally is hard. Al Dhafra's soils are sandy and often salty (around 60% of surface soil samples across the region fall in the very high salinity category), and farms rely on groundwater that is getting saltier.

## Our solution

Hydroponics grows crops in recycled nutrient water instead of soil, so poor soil is not a problem and far less freshwater is used.

- **Phone control and monitoring:** live readings for salinity, pH, nutrients, temperature and humidity, with remote control of pumps, fans, shading and dosing
- **AI assistant:** advice on nutrients, heat risk and harvest timing, plus early alerts for problems like a salinity spike or pump failure
- **Auto mode:** the AI keeps conditions in range to save water and electricity
- **Farm planner and impact calculator:** suggests crops for local heat and salty water (leafy greens, herbs, tomatoes, moringa leaves) and estimates water saved, imported food kilometres avoided and days from harvest to sale

## Health link

Produce can be harvested and sold within a day, so it stays fresher. Controlled growing needs little or no pesticide, which means less residue for families and less risk for farm workers. Residents also get easier access to fresh vegetables.

## Plans

### 1. Short-term: Improve the seedling trial
- Grow each of the five crops (pak choy, kangkung, spinach, basil, and chili) in its own **labelled tray** so results don't mix.
- Adjust **light and moisture** to keep the rockwool evenly damp and prevent fuzzy growth.
- Log daily sprouting times and issues for every crop separately.

### 2. Mid-term: Move to a nutrient water system
- Transfer healthy seedlings into a small **recirculating nutrient water system**.
- Test which crops handle **Al Dhannah's heat and salty water** conditions best.
- Add simple, low-cost **water monitoring** (salinity, pH, and temperature) before building any automation.

### 3. Long-term: Cooled greenhouse & local partnerships
- Connect the sensor readings to a **phone app with AI alerts and advice** to help beginners manage moisture, cooling, and dosing without guessing.
- Scale up to a **cooled greenhouse** designed for small growers.
- **Partner with local farms and agribusinesses** in Al Dhannah to pilot the system and supply fresher, pesticide-free produce to the town[cite: 3, 4, 5, 6, 7].

## What we will measure

- Water used per kilogram of produce compared with soil farming
- Imported food kilometres avoided
- Days from harvest to sale
- Local interest in fresh produce and moringa (short survey)

## Hardware: proof it works
This is a real hands-on trial, not a simulation. We started hydroponic seeds in rockwool with five crops. Video: [video link]. Photos are in the /photos folder.

| Crop | Result at day [X] |
|---|---|
| Pak choy | Sprouted in one night, dense seedlings, some cubes with fuzzy growth |
| Kangkung | Growing well |
| Spinach | Slow, fuzzy growth on some cubes |
| Basil | Not sprouted yet |
| Chili | Not sprouted yet (a slow crop) |

Two people outside our team followed our steps themselves: a family member (spinach and pak choy) and a friend (basil and chili). Both found it easy and not messy, but said it needs patience and careful seed placement.

## How it works
```mermaid
flowchart LR
  subgraph REAL["Real today, done by hand"]
    A["Seeds in rockwool"] --> B["Daily photos and notes"]
    B --> C["Trial log: sprouting and problems"]
    C --> D["Lessons: light, moisture, spacing"]
  end
  subgraph PLANNED["Planned, not built"]
    E["Sensors: salinity, pH, temperature"] --> F["Phone app"]
    F --> G["AI alerts and advice"]
  end
  D -.-> G
```

## Technical notes
We have no software code yet. The method is manual: soak seeds, cut rockwool into cubes, wet it, make holes, sow, keep evenly moist, give light. We track each crop with photos and notes. Nothing needs to be run. The planned system is sensors feeding a phone app with AI advice.

## Novelty
Hydroponics already exists in the UAE, mostly in big-city farms. Our approach is new in where and for whom: a small town with saline soil and only one farm, aimed at beginner local growers. We track each crop separately from the first trial, and we plan low-cost sensors with AI advice for small growers. You can see the crop-by-crop tracking in the video and the table above.

## What is real
Real: the seed trial, photos, video, tester feedback and the results above. We also used an AI assistant to review our photos. It suggested uneven moisture, low light and seed spacing as possible causes, which we have not confirmed.
Not built: sensors, phone app and AI alerts. We are not using simulated data.
