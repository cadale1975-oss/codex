graph TD
  E[Emotion]

  %% Tier 1: coarse affective families (standard)
  E --> PHA[Positive High Arousal]
  E --> PLA[Positive Low Arousal]
  E --> NHA[Negative High Arousal]
  E --> NLA[Negative Low Arousal]
  E --> MIX[Mixed / Complex]

  %% Tier 2: core families (standard)
  PHA --> JOY[Joy / Happiness]
  PHA --> EXC[Excitement / Enthusiasm]
  PHA --> PRI[Pride]
  PHA --> AWE[Awe]

  PLA --> CON[Contentment]
  PLA --> REL[Relief]
  PLA --> CAL[Calm / Serenity]
  PLA --> GRAT[Gratitude]
  PLA --> LOV[Love / Affection]

  NHA --> ANG[Anger]
  NHA --> FEA[Fear / Anxiety]
  NHA --> DIS[Disgust]
  NHA --> SHA[Shame]
  NHA --> GUIL[Guilt]
  NHA --> JEA[Jealousy]
  NHA --> ENV[Envy]
  NHA --> PAN[Panic]

  NLA --> SAD[Sadness]
  NLA --> DEP[Depression-like / Despair]
  NLA --> LON[Loneliness]
  NLA --> NUM[Numbness / Dissociation-like]
  NLA --> BOR[Boredom]
  NLA --> FAT[Fatigue / Exhaustion]

  MIX --> AMB[Ambivalence]
  MIX --> NOST[Nostalgia]
  MIX --> BIT[Bittersweet]
  MIX --> ADM[Admiration (mixed valence variants)]
  MIX --> COM[Compassion (pain + care)]
  MIX --> EMO[Emotional conflict]

  %% Tier 3: detailed subtypes (operational)
  %% Joy
  JOY --> CHE[Cheerfulness]
  JOY --> DEL[Delight]
  JOY --> ELT[Elation]
  JOY --> MIR[Mirth / Amusement]

  %% Excitement
  EXC --> ANT[Anticipatory excitement]
  EXC --> EAG[Eagerness]
  EXC --> INV[Interest / Engagement]

  %% Pride
  PRI --> ACC[Authentic pride (earned)]
  PRI --> HUB[Hubris (grandiose pride)]

  %% Awe
  AWE --> WON[Wonder]
  AWE --> ELEV[Elevation]
  AWE --> SUB[Small-self / Vastness]

  %% Contentment / Calm / Relief / Gratitude / Love
  CON --> SAT[Satisfaction]
  CON --> EAS[Ease]
  CAL --> TRA[Tranquility]
  CAL --> SAF[Safety / Secure feeling]
  REL --> RES[Resolution]
  REL --> UNB[Unburdened]
  GRAT --> APP[Appreciation]
  GRAT --> THA[Thankfulness]
  LOV --> ATT[Attachment warmth]
  LOV --> TEN[Tenderness]
  LOV --> CAR[Caring]
  LOV --> INT[Intimacy]

  %% Anger
  ANG --> IRR[Irritation]
  ANG --> ANN[Annoyance]
  ANG --> FUR[Fury / Rage]
  ANG --> IND[Indignation / Moral anger]
  ANG --> RESNT[Resentment]
  ANG --> FRU[Frustration]
  ANG --> HOS[Hostility]

  %% Fear / Anxiety / Panic
  FEA --> WAR[Worry]
  FEA --> APPH[Apprehension]
  FEA --> DRE[Dread]
  FEA --> TER[Terror]
  FEA --> SOCA[Social anxiety]
  FEA --> THR[Threat-activation]
  PAN --> ATTACK[Panic attack state]
  PAN --> OVR[Overwhelm]

  %% Disgust
  DIS --> REV[Revulsion]
  DIS --> CONTM[Contempt-like disgust]
  DIS --> MOR[ Moral disgust ]

  %% Shame / Guilt
  SHA --> EMB[Embarrassment]
  SHA --> HUM[Humiliation]
  SHA --> INADEQ[Inadequacy]
  SHA --> EXP[Exposure]
  GUIL --> REM[Remorse]
  GUIL --> REG[Regret]
  GUIL --> RESB[Responsibility burden]
  GUIL --> REP[Repair-drive guilt]

  %% Jealousy / Envy
  JEA --> THRT[Relationship threat jealousy]
  JEA --> SUS[Suspicion jealousy]
  ENV --> MAL[Malicious envy]
  ENV --> BEN[Benign envy (aspirational)]

  %% Sadness / Despair / Loneliness / Numbness
  SAD --> SOR[Sorrow]
  SAD --> GRF[Grief]
  SAD --> DISAP[Disappointment]
  SAD --> HURT[Hurt / Heartache]
  DEP --> HOP[Hopelessness]
  DEP --> HEL[Helplessness]
  DEP --> DES[Despair]
  LON --> ISO[Isolation]
  LON --> DISCON[Disconnection]
  NUM --> BLT[Blunted affect]
  NUM --> DET[Detachment]
  NUM --> SHUT[Shutdown]

  %% Boredom / Fatigue
  BOR --> APAT[Apathy]
  BOR --> RESTL[Restlessness boredom]
  FAT --> TIR[Tiredness]
  FAT --> BURN[Burnout-like exhaustion]

  %% Mixed / Complex details
  AMB --> PULL[Approach-avoid pull]
  NOST --> SWEET[Sweet nostalgia]
  NOST --> ACHE[Aching nostalgia]
  BIT --> JOYS[Joy-sad blend]
  COM --> EMP[Empathic pain]
  COM --> PROS[Prosocial warmth]
  EMO --> CONFL[Conflict state]
