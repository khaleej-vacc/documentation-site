# 2. Clearance Delivery Procedures
## 2.1 General provisions
Airways clearance/Ground Movement Planner (GMP) is responsible for validating routes and shall provide IFR clearance to departing aircraft. The controller shall assign the correct departure procedure to the aircraft based on the first point that is filed on the flight plan.

Where the flight plan contains an invalid route, level, or departure procedure, GMP must ensure that the error is corrected before the aircraft is given its clearance.

GMP is also responsible for minimizing taxiway delays and taxiway congestion for departing aircraft. During times of increased departure activity, aircraft are held at the gate to save fuel and lessen taxiway congestion.

---

## 2.2 Departure clearance
### 2.2.1 General
GMP is responsible for issuing clearances for departing aircraft. Pilots may be expected to report the following information on first contact: 

- Callsign;
- Aircraft type;
- Departure D-ATIS letter;
- Parking stand;
- Requested flight level;
- Destination;

### 2.2.2 Information contained in a departure clearance
An IFR clearance shall be in the following format:

- Callsign;
- Destination;
- Departure procedure;
- Initially cleared altitude;
- Assigned SSR code

GMP shall obtain a full readback of the clearance. If the pilot does not report the current ATIS letter on first contact, GMP shall pass the current ATIS letter and QNH.

Departing aircraft shall be instructed to remain on the delivery frequency and report ready to push before being handed off to GMC. This is so aircraft may be held at the gate, as per the procedures laid down in 2.6.

!!! example
    **Pilot**: "Hamad Clearance Delivery, QTR6M, Boeing 777-300ER, information X, stand B3, requesting FL310, to Melbourne."

    **Controller**: "QTR6M, Hamad Clearance Delivery, information X correct, cleared to Melbourne via the BUNDU2E departure, climb via the SID to altitude 4000FT, squawk 2613."

    **Pilot**: "Cleared to Melbourne via the BUNDU2E departure, climb via the SID to altitude 4000FT, squawk 2613, QTR6M."

    **Controller**: "QTR6M, readback correct, QNH 1016, report ready for pushback."

!!! info
    The initial cleared altitude is stated as "Climb via the SID." At Doha-Hamad, SIDs do not include a preset initial climb. The clearance issued corresponds to the first hard altitude restriction. It's crucial for controllers to understand the difference between standard "initial climb" phraseology and correctly use "climb via the SID" at Doha-Hamad.

!!! warning
    As per the Qatari eAIP "***Requests for the runway in use should be avoided.***" This must be adhered to on frequency, as outlined in section 2.3.1, where each SID is specific to its assigned runway.

### 2.2.3 Datalink clearance (DCL)
Aircraft clearance may also be delivered by DCL. This type of clearance reduces controller workload and frequency congestion. For suitably equipped aircraft, this will be through the ACARS system on board the aircraft.

!!! info
    Controllers shall ensure that DCL is available to be used at all times.

### 2.2.4 Aircraft requiring a reroute
Aircraft requiring a reroute shall not be given a DCL. Instead, a voice clearance must be used. This shall be communicated by ACARS datalink message or on frequency.

### 2.2.5 Voice clearance
Aircraft requesting clearance via voice shall be given a voice clearance as per the format in 2.2.2.

---

## 2.3 Departure Procedures
### 2.3.1 RNAV Standard instrument departures
Doha-Hamad primarily uses RNAV Standard Instrument Departures (SIDs), which are the preferred departure type for IFR aircraft.. Departing aircraft shall be assigned an appropriate RNAV departure according to the first fix in the flight plan and the direction of their flight plan.

Check the table below to see which SID corresponds to each runway. Keep in mind that these SIDs are assigned based on the flight's direction. 

For instance, flights departing the TMA toward the northeast will use runway 16L/34R, while those heading southwest will use runway 16R/34L. Note that the initial climb instructions are stated as "Climb via the SID."

!!! warning
    Controllers must ensure that the correct SID is assigned based on the specific runway and the flight's direction. If a runway does not have an assigned SID on the departure list, it is not an error. SIDs are runway-specific and depend on the flight’s direction. 
    
    Assigning an incorrect runway for a given direction will cause EuroScope to default to a radar-vectored departure, such as KASIS, IVENA, PARES, or DEMBO. If one of these four departures appears, it indicates that the runway assigned does not match the intended direction of flight, and the runway assignment should be reviewed and corrected accordingly.

!!! note
    The TULUB and LUBET departure are available for both runways and should be assigned based on runway capacity and the current departure rate. Coordination with the relevant APP controller is required if departing TULUB/LUBET traffic from 16L/34R.

<p align="center">
  <strong>Figure 2.3.1 - RNAV SIDs</strong><br>
</p>
| SID<br>16L   | Initial Climb | SID<br>16R   | Initial Climb | SID<br>34L   | Initial Climb | SID<br>34R   | Initial Climb |
|--------------|---------------|--------------|---------------|--------------|---------------|--------------|---------------|
| ALSEM2M      | 5000FT        | BUNDU2C      | 7000FT        | DATRI1W      | 4000FT        | ALSEM3E      | 4000FT        |
| ALVEN2M      | 5000FT        | DATRI1C      | 7000FT        | **LUBET2A**  | 10000FT       | ALVEN3E      | 4000FT        |
| KASIS2       | 5000FT        | IVENA3       | 5000FT        | LUBET1W      | 4000FT        | BUNDU3E      | 4000FT        |
| KUPRO1M      | 5000FT        | LUBET1C      | 6000FT        | PARES3       | 4000FT        | DEMBO3       | 4000FT        |
| LUBET1M      | 5000FT        | TULUB1C      | 6000FT        | **TULUB2A**  | 10000FT       | KUPRO2E      | 4000FT        |
| LUBET1Y      | 5000FT        | ULIKA1C      | 7000FT        | TULUB1W      | 4000FT        | LUBET2E      | 4000FT        |
| TULUB1M      | 5000FT        |              |               | **ULIKA2A**  | 4000FT        | LUBET2Z      | 4000FT        |
| VAXIN2M      | 5000FT        |              |               | ULIKA1W      | 4000FT        | TULUB2E      | 4000FT        |
|              |               |              |               |              |               | VAXIN3E      | 4000FT        |


### 2.3.2 Continuous Climb Operations
The TULUB2A, LUBET2A and ULIKA2A are specifically designed to allow continuous climb operations, maximising airspace efficiency and reducing fuel burn. These should be utilised where available, however it should be noted that there are time constraints applied to them. The ULIKA2A departure is available from 22:00 to 01:00 UTC the following day, while the TULUB2A and LUBET2A are available from 07:00 to 04:00 UTC the following day. vSID will issue these SIDs automatically based upon time of day, prioritising the continuous climb operations of the 2A SIDs where possible.

### 2.3.3 RNP Radar Departure
The RNP radar departure procedure shall be used when aircraft are unable to accept one of the published RNP departures. Whereas regular RNP departures follow a prescribed track until leaving the Doha TMA, the RNP radar departures proceed to a fix beyond the extended runway centerline before continuing along the transition out of the TMA.

An RNP radar departure clearance shall contain the following information:

- Callsign;
- Destination;
- RNP radar departure + transition;
- Initial climb;
- Assigned SSR code

Aircraft on an RNP radar departure shall have the appropriate SID inserted on the departure list (**e.g. KASIS2xBUNDU**). The KASIS and IVENA procedures have an initial climb altitude of **5000 feet**, whereas the DEMBO and PARES procedures have an initial climb altitude of **4000 feet**.

!!! example
    **Pilot**: "Hamad Clearance Delivery, IGO1346, Airbus A320, information T, stand G1, requesting FL310, to Delhi, unable standard SIDs."

    **Controller**: "IGO1346, Hamad Clearance Delivery, information T correct, cleared to Delhi via the KASIS2 departure, BUNDU transition, climb via the SID to altitude 5000FT, squawk 2612."

    **Pilot**: "Cleared to Delhi via the KASIS2 departure, BUNDU transition, climb via the SID to altitude 5000FT, squawk 2612, IGO1346."

    **Controller**: "IGO1346, readback correct, QNH 1016, report ready for pushback."

### 2.3.4 Radar Vector Departure
The Radar-Vectored Departure procedure shall be used when aircraft are unable to accept an RNP departure, such as one with outdated nav data. Whereas RNP departures follow a prescribed track until leaving the Doha TMA, Radar-Vectored Departures are given radar vectors to the first fix.

A Radar-Vectored Departure clearance shall contain the following information:

- Callsign;
- Destination;
- Departure instructions;
- Initial climb;
- Assigned SSR code

Aircraft on a radar vectors departure shall have the text RDV inserted to the scratchpad section of their entry on the departure list. Aircraft assigned a radar vector departure should be given the runway that best matches their direction of flight. 

Runway 16L/34R should be used for eastbound departures, while runway 16R/34L is designated for westbound departures. The initial climb for runway 16L/34R shall be set to **4000 feet**, while for runway 16R/34L, it shall be set to **3000 feet**.

Departures heading eastbound shall be handed over to Doha Approach (East), while those heading westbound shall be transferred to Doha Approach (West).

!!! example
    **Pilot**: "Hamad Clearance Delivery, TCM1TM, Airbus A320, stand 512, clearance to Jeddah, unable RNAV, with information Z on board."

    **Controller**: "TCM1TM, Hamad Clearance Delivery, information Z correct, cleared to Jeddah via radar vectors, after departure runway 34L, fly runway heading, maintain 3000FT, squawk 2610."
    

    **Pilot**: "Cleared to Jeddah via radar vectors, after departure runway 34L, fly runway heading, maintain 3000FT, squawk 2610, TCM1TM."

    **Controller**: "TCM1TM, readback correct, QNH 1014, report ready for pushback."

---

## 2.4 Rerouting aircraft
An aircraft shall be issued a reroute by GMP if the pilot’s route doesn’t comply with the standard routes laid out in Table 2-2. 

Several routing restrictions exist within Qatari airspace and are detailed in the Qatari Route Manual which must be complied with when issuing a departure clearance. 

If an aircraft requires a reroute, they shall be informed of such as soon as they have connected to the network by private message or on frequency. The use of “.rte" and “.rtef" aliases are encouraged.

The Khaleej vACC Operations Department maintains an up-to-date route database on SimBrief. These routes can be accessed by selecting the "User Submitted Routes" option, highlighted in purple, when planning a flight.

!!! example
    **Controller**: "QTR30N, cleared to Zagreb via the TULUB2A departure, ALSEM - B457 - KINID, flight planned route. Climb via the SID altitude 10000FT, squawk 2612."

<p align="center">
  <strong>Figure 2.2 - Standard Routes</strong><br>
</p>
| Destination                                                            | Level Restriction | Routing                       |
|------------------------------------------------------------------------|-------------------|-------------------------------|
| Northern Emirates (OMDB, OMDW, OMSJ, OMRK, OMFJ) (FL210 @ ASTOG)       | FL210             | ALSEM L305 ASTOG              |
| Southern Emirates (OMAA, OMAD, OMAM, OMAL)                             | FL210             | KUPRO                         |
| Transiting Tehran FIR (FL230 @ DASUT)                                  | FL230             | VAXIN T800 DASUT              |
| Transiting Tehran FIR (FL190 @ RAGAS)                                  | FL190             | ALVEN P550 RAGAS              |
| Bahrain (OBBI, OBBS, OBKH)                                             | 12,000FT          | TULUB                         |
| Transiting Bahrain FIR onwards landing Kuwait FIR                      | FL260             | TULUB B457 KINID              |
| Transiting Jeddah FIR onwards landing Kuwait FIR                       | FL260             | TULUB M444 KINID              |
| Transiting Kuwait FIR                                                  | FL260             | LUBET L934 IMLAD              |


---

## 2.5 Requested cruising level
### 2.5.1 Level restrictions
Aircraft routes out of the aerodrome must comply with all routing and level restrictions as described in section 7.1 of the [Khaleej vACC Training vMATS](https://docs.khaleejvacc.net/Training%20vMATS/%28S1%29%20Developing%20Controller%20Training%20vMATS/7.%20Cruising%20Flight%20Levels/01-%207.1%20Cruising%20Flight%20level/). This is based on direction and type of flight. 

Should an aircraft file an invalid cruise level, GMP shall advise the aircraft of this when delivering the clearance. In all cases, the next lowest valid cruise level shall be assigned, and the aircraft advised.

---

## 2.6 Delay mitigation
### 2.6.1 Target off-block time (TOBT)
When A-CDM procedures are active, pilots must report their confirmed TOBT on vacdm.vatsim.me, which is then displayed in the controller's client on the departure list. A fully green time indicates a confirmed TOBT. If a pilot has not confirmed their TOBT, the controller should request it on frequency and update the departure list accordingly.

The TOBT system allows aircraft to push back, taxi to the runway holding point, and depart on schedule without extended delays in the departure queue. If an aircraft reports ready for pushback before its assigned TOBT, it will be instructed to hold position and will be given its place in the pushback sequence, unless aerodrome conditions permit and a slot is available. If an aircraft is cleared for push and start but does not begin pushing within 2-5 minutes, the pushback clearance is canceled, and a new TOBT is assigned.

!!! example
    **Controller**: "QTR1, hold position. Number 5 for startup, expect pushback at time 15:00z."

---

## 2.7 Runway change procedure
AIR shall provide ample notice to GMP before changing runway configuration. The last departure using the old configuration shall be coordinated between AIR, GMP, GMC and APP/DEP. 

Aircraft that have already been cleared to depart using the old configuration shall be re-cleared if they have not already requested pushback.

---

## 2.8 VFR aircraft
VFR operations at Hamad are at the discretion of AIR. At any time, AIR and Approach may impose partial or full restrictions on VFR operations out of OTHH, such as in IMC or during periods of increased IFR activity. It is imperative that GMP is in continuous coordination with AIR for departing VFR traffic. A VFR clearance shall only be issued after prior coordination with AIR.

During such restrictions, VFR traffic may be advised to operate from Doha International Airport (OTBD) instead.

### 2.8.1 VFR departures
VFR traffic shall be cleared via the most appropriate VFR route towards their destination. If necessary, the clearance may be amended by AIR prior to departure.

All VFR departures shall be assigned a discrete SSR code so that they may be identified on radar.

!!! example
    **Pilot**: "Hamad Clearance Delivery, A7-LDW, Cirrus SR22, request clearance to Doha International, information X."

    **Controller**: "A7-LDW, Hamad Clearance Delivery, cleared to Doha International via HZM, altitude 1000FT VFR, squawk 2613."

    **Pilot**: "Cleared to Doha International via HZM, altitude 1000FT VFR, squawk 2613, A7-LDW."

    **Controller**: "A7-LDW, readback correct, information X correct, QNH 1016, report ready for start-up."

    **Pilot**: "QNH 1016, wilco, A7-LDW."

### 2.8.2 VFR departures entering controlled airspace
Any VFR aircraft leaving the CTR and intending to enter controlled airspace (above 2,000FT outside the CTR) must be coordinated with Doha Approach before the clearance is issued. Otherwise, they shall be instructed to remain clear of controlled airspace after leaving the CTR.

All VFR departures shall be assigned a discrete SSR code so that they may be identified on radar.

!!! example
    **Pilot**: "Hamad Clearance Delivery, A7-LDZ, Cirrus SR22, request departure to the north via TTL, altitude 3500FT."

    **Controller**: "A7-LDZ, Hamad Clearance Delivery, cleared via TTL, altitude 3500FT VFR, squawk 2612."

    **Pilot**: "Cleared via TTL, altitude 3500FT VFR, squawk 2612, A7-LDZ."

    **Controller**: "A7-LDZ, readback correct, information X current, QNH 1016, report ready for start-up."

    **Pilot**: "QNH 1016, wilco, A7-LDZ."

### 2.8.3 VFR circuits
VFR traffic wishing to remain in the circuit shall be cleared only after prior coordination with AIR.

As per the possible restrictions mentioned in 2.8, VFR traffic may be encouraged to carry out circuits at OTBD during periods of increased IFR activity. GMP must coordinate with AIR in such cases and relay the information to the pilot.

VFR circuits shall not be permitted out of OTHH if any of the aforementioned restrictions from AIR or Approach are in effect.

All VFR circuit traffic shall be assigned a discrete SSR code.

VFR aircraft shall be instructed to conduct circuits on the western runway at an altitude of 1,000FT (left-hand circuits for runway 34L and right-hand circuits for runway 16R), as detailed in section 4.10.3 of the Air Control procedures.

!!! example
    **Pilot**: "Hamad Clearance Delivery, A7-LDW, Cirrus SR22, request clearance for circuit patterns, information X."

    **Controller**: "A7-LDW, Hamad Clearance Delivery, cleared left-hand circuit runway 34L, altitude 1000FT VFR, squawk 2610."

    **Pilot**: "Cleared left-hand circuit runway 34L, altitude 1000FT VFR, squawk 2610, A7-LDW."

    **Controller**: "A7-LDW, readback correct, information X correct, QNH 1016, report ready for start-up."

    **Pilot**: "QNH 1016, wilco, A7-LDW."
