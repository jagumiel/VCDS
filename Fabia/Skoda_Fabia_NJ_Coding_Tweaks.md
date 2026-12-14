# Skoda Fabia III (NJ) — Offline VCDS tweak tutorials

> Research companion in Spanish: [Advanced guide for a 2021 Fabia NJ](Guia_Avanzada_VCDS_Fabia_NJ_MY2021.md). It documents compatibility evidence, source coverage, backup workflow and gaps. The catalog below remains a source-derived inventory; a listed procedure is not proof that the channel exists on every car.

**Model:** Fabia III (NJ), 2014–2021. The contents cover 61 original tweaks and 17 additional findings. For oil, temperatures, wear and live data, see the [MY2021 diagnostics guide](Guia_Avanzada_VCDS_Fabia_NJ_MY2021.md#lectura-de-datos-en-vivo).

> Before coding, save a full VCDS Auto-Scan and original coding/adaptation values. Use stable voltage, ignition on and engine off. Availability depends on installed modules and equipment. Verify the channel shown by your own controller; never guess a value. Do not disable legally required lighting or safety features.

## Contents

[Infotainment, displays and connectivity](#infotainment-displays-and-connectivity) · [Lighting and visibility](#lighting-and-visibility) · [Doors, windows and mirrors](#doors-windows-and-mirrors) · [Wipers and rain functions](#wipers-and-rain-functions) · [Driving, braking and vehicle behavior](#driving-braking-and-vehicle-behavior) · [Dashboard, alerts and convenience](#dashboard-alerts-and-convenience) · [Other](#other) · [Community additions index](#community-additions-index)

[Backup and rollback](#standard-workflow-for-every-coding-change)

### Infotainment, displays and connectivity

- [(01) Activate “Green Score Monitor” mode](#tweak-01) — Adds the ECO MODE graph to MIB2 Amundsen/Bolero.
- [(02) Activate Driving School mode](#tweak-02) — Adds a driving-school view to Amundsen/Bolero, including indicators and speed.
- [(03) Activate hidden menu](#tweak-03) — Enables the MIB2 green test/engineering menu (source warns that changes made there may lock up or prevent MIB2 startup).
- [(04) Activate Off-Road Mode on MIB2](#tweak-04) — Adds the Offroad Information screen to a navigation-equipped MIB2 Amundsen.
- [(05) Add CarPlay / Android Auto after activating SmartLink MIB2 2xxT](#tweak-05) — Adds smartphone projection to compatible MIB2 SmartLink systems (check the article’s unit/part-number prerequisites).
- [(06) Change Bolero start logo](#tweak-06) — Selects a different startup logo for the Bolero radio.
- [(07) Change the vehicle image in MIB2](#tweak-07) — Changes the vehicle graphic shown by Bolero/Amundsen/Columbus MIB2.
- [(08) Deactivate AM frequency](#tweak-08) — Removes/disables the AM band in the radio interface.
- [(09) Deactivate MirrorLink](#tweak-09) — Removes/disables MirrorLink from MIB SmartLink.
- [(10) Enable USB port for iPhone CarPlay (retrofit)](#tweak-10) — Enables CarPlay via a compatible MIB2 USB port after SmartLink activation and USB/cable retrofit.
- [(11) Lock CD/DVD eject button](#tweak-11) — Locks or unlocks the infotainment CD/DVD eject control.
- [(12) Microphone sensitivity adjustment](#tweak-12) — Adjusts hands-free microphone level.

### Lighting and visibility

- [(13) DRL only in Auto position](#tweak-13) — Restricts daytime running lights to the headlight switch’s Auto position.
- [(14) Coming / Leaving Home with fog lamps](#tweak-14) — Uses the fog lamps for Coming Home/Leaving Home.
- [(15) Coming / Leaving Home with fog lamps, Xenon and LEDs](#tweak-15) — Adds fog lamps alongside LED/Xenon lighting for Coming Home/Leaving Home; source warns that several coding lines are involved.
- [(16) Coming Home automatic](#tweak-16) — Activates Coming Home automatically without a headlight-flash action.
- [(17) Coming Home on opening the driver’s door](#tweak-17) — Triggers Coming Home when the driver’s door is opened instead of when the key is removed.
- [(18) Corner Lights](#tweak-18) — Uses fog lamps as cornering lights.
- [(19) Corner Lights with turn signals](#tweak-19) — Lights the corresponding side when its turn signal is activated.
- [(20) DRL deactivation with handbrake](#tweak-20) — Switches DRLs off when the handbrake is applied.
- [(21) DRL on/off via display](#tweak-21) — Adds a display setting to enable/disable DRLs on supported infotainment. The source explicitly says to check local regulations and inspection requirements.
- [(22) Flash mode lights during emergency braking](#tweak-22) — Flashes brake/indicator lights during emergency braking.
- [(23) Flashing headlights with fog lights](#tweak-23) — Allows fog lamps to operate together with high beam.
- [(24) Rear lights with DRL](#tweak-24) — Turns on rear lights together with daytime running lights (Scandinavian DRL behavior).
- [(25) Fog lights as DRL](#tweak-25) — Uses fog lights as daytime running lights.
- [(26) US turn signal](#tweak-26) — Configures US-style indicator behavior; source notes multiple coding lines.

### Doors, windows and mirrors

- [(27) Window operation with ignition off](#tweak-27) — Allows windows to be operated with ignition off and a door open.
- [(28) Automatic door locking](#tweak-28) — Locks doors automatically from approximately 15 km/h.
- [(29) Automatic door unlocking after 30 seconds](#tweak-29) — Re-lock/unlock behavior when the vehicle has been unlocked but no door is opened within 30 seconds (see source wording and exact behavior).
- [(30) Automatic door unlocking](#tweak-30) — Unlocks doors when the ignition key is removed.
- [(31) Automatic door unlocking with DSG in P](#tweak-31) — Unlocks doors when the DSG selector is moved to Park.
- [(32) Automatic window closure when locked](#tweak-32) — Closes windows when locking and adds a door-settings menu option on supported vehicles.
- [(33) Automatically folding mirrors](#tweak-33) — Folds mirrors on vehicle lock; requires electrically folding mirrors.
- [(34) Mirror folding with remote control](#tweak-34) — Adds/sets mirror folding via remote locking; requires folding-mirror equipment.
- [(35) Door lock/unlock confirmation (beep/horn)](#tweak-35) — Enables audible lock/unlock confirmation using alarm beep or horn.
- [(36) Programming a Remote Control](#tweak-36) — Pairs a remote control with central locking; read the article warning and ensure all intended remotes are available.
- [(37) Resetting the Remote Controls](#tweak-37) — Resets remotes paired to the vehicle; source warns that all remotes will be affected.

### Wipers and rain functions

- [(38) Wiper position menu on screen](#tweak-38) — Adds the wiper service/replacement position to the display menu.
- [(39) Wipers on key removal](#tweak-39) — Configures whether wipers stop immediately when the key is removed or return to their resting position.
- [(40) Deactivate rear wiper when reversing](#tweak-40) — Changes rear-wiper behavior when reverse is selected.
- [(41) Tear Wiping](#tweak-41) — Adds an extra wipe after using the windscreen washer to clear remaining water.

### Driving, braking and vehicle behavior

- [(42) Brake disc drying](#tweak-42) — Adjusts brake-disc drying intensity, intended to reduce wet-weather braking noise/response variation.
- [(43) Electronic differential lock (XDS)](#tweak-43) — Adjusts XDS behavior; this is a brake-based traction/stability function.
- [(44) Hill Start Assist](#tweak-44) — Adjusts Hill Start Assist behavior.
- [(45) Increase gas pedal sensitivity](#tweak-45) — Alters accelerator response (source notes the effect is more pronounced with DSG than manual transmission).
- [(46) Modifying power steering hardness](#tweak-46) — Selects softer/Comfort or firmer/Dynamic steering assistance settings.
- [(47) Start/Stop deactivation](#tweak-47) — Disables Start/Stop through coding; the exact coding lines depend on vehicle configuration.
- [(48) Radar deactivation speed (or reversing camera)](#tweak-48) — Sets the speed at which parking radar and/or rear camera deactivate.

### Dashboard, alerts and convenience

- [(49) Change warning thresholds for icy conditions](#tweak-49) — Sets the outside-temperature threshold for the ice-risk warning.
- [(50) Comfort turn signal](#tweak-50) — Sets the number of flashes for lane-change/comfort indicators.
- [(51) Correction of OBD consumption display](#tweak-51) — Adjusts the onboard-computer fuel-consumption display calibration.
- [(52) Deactivate open door alarm with ignition](#tweak-52) — Disables the warning triggered by opening a door with ignition on (source describes selector position P).
- [(53) Deactivate parking aid activation beep](#tweak-53) — Disables the beep when reverse is selected or parking aid is activated manually.
- [(54) Delete belt alarm](#tweak-54) — Suppresses the seat-belt audible warning and instrument warning lamp. This affects a safety reminder; retain seat-belt use and check legal requirements.
- [(55) Disable horn without ignition](#tweak-55) — Enables/disables horn operation with ignition off.
- [(56) Disable parking-assist audio reduction](#tweak-56) — Prevents audio volume reduction when reverse/parking aid is active.
- [(57) Needle check](#tweak-57) — Activates instrument-needle sweep at startup.
- [(58) Oil temperature on OBD](#tweak-58) — Displays engine-oil temperature in the onboard computer.
- [(59) Refuel quantity display on OBD](#tweak-59) — Displays estimated fuel quantity needed to fill the tank.
- [(60) Lap Timer](#tweak-60) — Adds a stopwatch to the onboard computer; source says it is for vehicles with a color OBD display.

### Other

- [(61) Automatic interior-light fade](#tweak-61) — Makes interior lights (door handles, dashboard, centre console) fade in/out instead of switching abruptly.

### Community additions index

- [(F01) Key-left-in-ignition chime](#forum-01) — Adds a warning ding when the key is left in the ignition; listed as a Carista feature.
- [(F02) Adjust automatic-light sensitivity](#forum-02) — Makes the Auto Light sensitivity setting available in the radio; requires Light Assist according to the forum.
- [(F03) Dim LED DRLs with indicators](#forum-03) — Dims the corresponding LED daytime running light while the turn signal flashes.
- [(F04) Coming/Leaving Home using DRLs, without fog lamps](#forum-04) — Uses DRL channels for the Coming/Leaving Home function when fog lamps are absent.
- [(F05) Coming/Leaving Home without a light sensor](#forum-05) — Configures several exterior-light channels for approach lighting on cars without a light sensor.
- [(F06) Dim number-plate lamps when boot is open](#forum-06) — Sets the brightness of the number-plate lamps while the boot is open.
- [(F07) Amber mirror indicators with interior lighting](#forum-07) — Activates the mirror indicator lamps with the interior-light function.
- [(F08) Parking sensor trajectory display](#forum-08) — Enables the path/trajectory overlay in the optical parking display.
- [(F09) Rear-window tear wipe](#forum-09) — Enables a post-wash wipe for the rear window; distinct from the existing front-screen tear wipe.
- [(F10) Enable Hill Hold Control](#forum-10) — Forum describes an activation coding separate from the existing Hill Start Assist setting adjustment; availability is inconsistent.
- [(F11) Fog-lamp coding after retrofit](#forum-11) — Adds coding for fog lamps after hardware installation; this is a retrofit procedure, not a software-only tweak.
- [(F12) Show Climatronic fan speed in Auto mode](#forum-12) — Displays blower speed in Auto mode on compatible Climatronic units (not manual air conditioning).
- [(F13) Lower passenger mirror in reverse](#forum-13) — Tilts the passenger mirror down in reverse; requires compatible mirror position memory and equipment.
- [(F14) Add selectable ESC Sport / ESC mode](#forum-14) — Community reports describe adding ESC Sport and possibly ESC Off to the vehicle’s ESC settings; the exact menu options and coding compatibility need checking on this car.
- [(F15) Register a replacement battery](#forum-15) — Updates the battery-management data in the Gateway after battery replacement, if those adaptation channels are available.
- [(F16) Rear window heater timer](#forum-16) — Adjusts the heated rear window timeout on BCMs that expose the timer.
- [(F17) Acceleration display candidate](#forum-17) — A pre-facelift cluster label suggests a display option. Check whether the installed cluster exposes it.

## Tutorials

### Standard workflow for every coding change

1. Park safely, apply the parking brake, switch the engine off and connect VCDS. Turn the ignition on without starting the engine. Use a regulated battery support supply for long sessions; do not code with low voltage.
2. Save an Auto-Scan and save the original coding/adaptation values for the target controller. Change one function at a time and record the old value so it can be restored.
3. Open the controller and menu named in the procedure. If the controller, channel, label, byte, or access code is not present or is rejected, stop. Do not substitute a similarly named value from another car.
4. Enter a Security Access code only when that procedure specifies one. Then write the stated value and confirm the VCDS result.
5. Close the controller, switch the ignition off for about 30 seconds, then on again. Check the function while parked, read faults in the affected controller and restore the saved value if the result is wrong.

The article-specific procedures below use source-tested labels and values, but the original reports mostly concern earlier Fabia NJ configurations. They are not confirmed on every facelift or on this MY2021 car. Lighting changes must also comply with local road rules.

### Tweak 01

**Activate “Green Score Monitor” mode**

**Purpose:** Adds the ECO MODE graph to MIB2 Amundsen/Bolero.

**Procedure:** Open 5F → Security Access 20103 → Adaptation. Set `Car_Function_Adaptations_Gen2-menu_display_user_eco_rating` and `Car_Function_Adaptations_Gen2-menu_display_user_eco_rating_over_threshold_high` to active.

[↑ Topic](#infotainment-displays-and-connectivity) · [Contents](#contents)

### Tweak 02

**Activate Driving School mode**

**Purpose:** Adds a driving-school view to Amundsen/Bolero, including indicators and speed.

**Procedure:** Open 5F → Security Access 20103 → Adaptation. Set `Vehicle function list CAN-Driving_school`, `Vehicle menu operation-menu_display_driving_school`, and `Vehicle menu operation-menu_display_driving_school_over_threshold_high` to active.

[↑ Topic](#infotainment-displays-and-connectivity) · [Contents](#contents)

### Tweak 03

**Activate hidden menu**

**Purpose:** Enables the MIB2 green test/engineering menu (source warns that changes made there may lock up or prevent MIB2 startup).

**Procedure:** MIB2 only: open 5F → Security Access S12345 → Adaptation → `Developer mode` = activated. Restart MIB2 and hold MENU until test mode appears. Changes inside the hidden menu can lock or prevent the unit from starting.

[↑ Topic](#infotainment-displays-and-connectivity) · [Contents](#contents)

### Tweak 04

**Activate Off-Road Mode on MIB2**

**Purpose:** Adds the Offroad Information screen to a navigation-equipped MIB2 Amundsen.

**Procedure:** Navigation-equipped MIB2 Amundsen: open 5F → Security Access 20103 → Adaptation. Set `Car_Function_List_BAP_Gen2-compass_0x15`, `Car_Function_Adaptations_Gen2-menu_display_Compass`, and `Car_Function_Adaptations_Gen2-menu_display_Compass_over-threshold_high` to active.

[↑ Topic](#infotainment-displays-and-connectivity) · [Contents](#contents)

### Tweak 05

**Add CarPlay / Android Auto after activating SmartLink MIB2 2xxT**

**Purpose:** Adds smartphone projection to compatible MIB2 SmartLink systems (check the article’s unit/part-number prerequisites).

**Procedure:** For compatible MIB2 units with reference MST2_EU_SK_ZR_P02XXT: open 5F → Security Access 20103 → Adaptation. Set `Vehicle Configuration – Apple_DIO` and `Vehicle Configuration – Google_GAL` to Enabled.

[↑ Topic](#infotainment-displays-and-connectivity) · [Contents](#contents)

### Tweak 06

**Change Bolero start logo**

**Purpose:** Selects a different startup logo for the Bolero radio.

**Procedure:** This is for MIB2 Bolero units only; it does not apply to the Swing MIB. With ignition on, open **5F – Information Electronics → Security Access – 16**, enter `20103`, then **Coding – 07 → Long Coding Helper → Byte 18**. Set the three logo bits as follows: Škoda `000`, RS `001`, L&K `011`, Monte Carlo `111`, Scout `010`, Greenline `100` (Bit 0, Bit 1, Bit 2 respectively; 1 = enabled). Write the coding, restart the MIB and check the startup logo. Save the original Byte 18 first. If Byte 18 or those bit labels are not available, stop.

[↑ Topic](#infotainment-displays-and-connectivity) · [Contents](#contents)

### Tweak 07

**Change the vehicle image in MIB2**

**Purpose:** Changes the vehicle graphic shown by Bolero/Amundsen/Columbus MIB2.

**Procedure:** The source procedure is for MIB2 and primarily for a retrofit. With ignition on, open **5F – Information Electronics → Security Access – 16**, enter `20103`, then **Coding – 07 → Long Coding Helper**. Set Byte 0–2 to the matching vehicle code: Fabia hatch `03 62 00`; Fabia Combi `03 62 02`. Save the three original bytes before writing. Restart the infotainment and check the vehicle graphic and related menus. If the unit does not expose these bytes or it is not MIB2, do not apply the code. This procedure is not a way to add RS/Monte Carlo graphics to Swing MIB.

[↑ Topic](#infotainment-displays-and-connectivity) · [Contents](#contents)

### Tweak 08

**Deactivate AM frequency**

**Purpose:** Removes/disables the AM band in the radio interface.

**Procedure:** With ignition on, open **5F – Information Electronics → Coding – 07 → Long Coding Helper → Byte 14**. Enable **Bit 1 (`AM_disable`)**, save the coding, restart the infotainment and confirm AM is absent while FM still works. Restore the original bit to bring AM back. No Security Access is specified by the source. If Byte 14/Bit 1 is not labelled accordingly, stop.

[↑ Topic](#infotainment-displays-and-connectivity) · [Contents](#contents)

### Tweak 09

**Deactivate MirrorLink**

**Purpose:** Removes/disables MirrorLink from MIB SmartLink.

**Procedure:** With ignition on, open **5F – Information Electronics → Security Access – 16**, enter `20103`, then **Adaptation – 10**. Select `Vehicle configuration-Mirror_link` and change its value to `Disabled`. Save and restart the MIB; check SmartLink. To restore MirrorLink, return the channel to its recorded original value. This removes the MirrorLink option; it does not activate Android Auto or change a Swing MIB into a compatible SmartLink unit.

[↑ Topic](#infotainment-displays-and-connectivity) · [Contents](#contents)

### Tweak 10

**Enable USB port for iPhone CarPlay (retrofit)**

**Purpose:** Enables CarPlay via a compatible MIB2 USB port after SmartLink activation and USB/cable retrofit.

**Procedure:** This retrofit procedure requires a compatible MIB2, activated SmartLink, and the specified USB data port/cable (the source gives port `5Q0 035 726 E`; physical connector pinning may need modification). With ignition on, open **5F → Coding – 07 → Long Coding Helper → Byte 19**, enable Bits 6 and 7 (`C0 USB Configuration: USB and iPhone Functionality`) and save. Optional second step: **5F → Security Access – 16 → `20103` → Adaptation – 10**, select `Interface for external media activation – connection 1`, set `activated`, save. Restart the MIB by holding Power until it reboots, then test with a data-capable USB cable. Do not use this on Swing MIB or without the compatible USB hardware.

[↑ Topic](#infotainment-displays-and-connectivity) · [Contents](#contents)

### Tweak 11

**Lock CD/DVD eject button**

**Purpose:** Locks or unlocks the infotainment CD/DVD eject control.

**Procedure:** With ignition on, open **5F – Information Electronics → Adaptation – 10**. Search for `Ejector lock`, `Auswurfssperre` or `CD Eject Button`. Set the channel to `Active` to lock the eject control, or `Off` to restore normal operation, then save. No access code is specified. This only applies to a unit with a CD/DVD mechanism and an exposed channel.

[↑ Topic](#infotainment-displays-and-connectivity) · [Contents](#contents)

### Tweak 12

**Microphone sensitivity adjustment**

**Purpose:** Adjusts hands-free microphone level.

**Procedure:** With ignition on, open **5F – Information Electronics → Security Access – 16**, enter `20103`, then **Adaptation – 10**. Select `Microphone sensitivity` or `Mikrofonempfindlichkeit`; read and record the current value in dB, choose a small adjustment from the values offered, and save. Test a hands-free call while parked and ask the other party about clarity/noise. Restore the recorded value if clipping or low volume results. If no such channel exists, stop.

[↑ Topic](#infotainment-displays-and-connectivity) · [Contents](#contents)

### Tweak 13

**DRL only in Auto position**

**Purpose:** Restricts daytime running lights to the headlight switch’s Auto position.

**Procedure:** Open 09 → Security Access 31347 → Adaptation. Set `Daytime running lights—Daytime running lights only in the AUTO position` to active.

[↑ Topic](#lighting-and-visibility) · [Contents](#contents)

### Tweak 14

**Coming / Leaving Home with fog lamps**

**Purpose:** Uses the fog lamps for Coming Home/Leaving Home.

**Procedure:** With ignition on, open **09 – Central Electrics → Security Access – 16**, enter `31347`, then **Adaptation – 10**. Select `Comfort illumination-Coming Home Leuchten` and set it to `Fog light`. Save. Check that the car has fog lamps and that Coming/Leaving Home is already enabled; test only while parked. If the channel is absent, do not use the multi-channel LED/Xenon procedure in tweak 15 as a substitute.

[↑ Topic](#lighting-and-visibility) · [Contents](#contents)

### Tweak 15

**Coming / Leaving Home with fog lamps, Xenon and LEDs**

**Purpose:** Adds fog lamps alongside LED/Xenon lighting for Coming Home/Leaving Home; source warns that several coding lines are involved.

**Procedure:** This source recipe uses five changes in **09 – Central Electrics → Security Access – 16 (`31347`) → Adaptation – 10**. First set `Comfort illumination-Coming Home Leuchten` to `Low Beam`. Then set `Leuchte 12NL LB45-Lichtfunktion E 12` = `Coming Home oder Leaving home Aktiv`, `Leuchte 12NL LB45-Dimmwert EF 12` = `100`, `Leuchte 13NL RB5-Lichtfunktion E 13` = `Coming Home oder Leaving home Aktiv`, and `Leuchte 13NL RB5-Dimmwert EF 13` = `100`. Save each channel and verify labels/installed lamp type before changing. If any channel differs or the car lacks the listed lamp outputs, stop; restore each original value if the lighting behaves unexpectedly.

[↑ Topic](#lighting-and-visibility) · [Contents](#contents)

### Tweak 16

**Coming Home automatic**

**Purpose:** Activates Coming Home automatically without a headlight-flash action.

**Procedure:** With ignition on, open **09 – Central Electrics → Security Access – 16**, enter `31347`, then **Adaptation – 10**. Select `Comfort illumination-Coming Home Status`, change the value to `automatic`, and save. Test Coming Home after switching off the car. This changes activation behavior; it does not add the lighting hardware or light sensor.

[↑ Topic](#lighting-and-visibility) · [Contents](#contents)

### Tweak 17

**Coming Home on opening the driver’s door**

**Purpose:** Triggers Coming Home when the driver’s door is opened instead of when the key is removed.

**Procedure:** With ignition on, open **09 – Central Electrics → Security Access – 16**, enter `31347`, then **Adaptation – 10**. Select `Comfort illumination-Coming Home Einschaltereignis` and set `Driver door`; save and test by opening the driver’s door after a normal shutdown. If that event option is unavailable, retain the original value.

[↑ Topic](#lighting-and-visibility) · [Contents](#contents)

### Tweak 18

**Corner Lights**

**Purpose:** Uses fog lamps as cornering lights.

**Procedure:** This source procedure uses six adaptations in **09 – Central Electrics → Security Access – 16 (`31347`) → Adaptation – 10**. Set `Leuchte12NL LB45-Lichtfunktion D 12` = `Abbiegelicht links`, `Leuchte12NL LB45-Dimmwert CD 12` = `100` for halogen or `127` for LED, and `Leuchte12NL LB45-Dimming Direction CD 12` = `maximize`. Repeat for right side: `Leuchte13NL RB5-Lichtfunktion D 13` = `Abbiegelicht rechts`, `Leuchte13NL RB5-Dimmwert CD 13` = `100` for halogen or `127` for LED, and `Leuchte13NL RB5-Dimming Direction CD 13` = `maximize`. Only do this if those fog-lamp channels and lamp types match your car. Save originals and verify each side while stationary; stop if labels differ.

[↑ Topic](#lighting-and-visibility) · [Contents](#contents)

### Tweak 19

**Corner Lights with turn signals**

**Purpose:** Lights the corresponding side when its turn signal is activated.

**Procedure:** With ignition on, open **09 – Central Electrics → Security Access – 16**, enter `31347`, then **Adaptation – 10**. Select `static AFS Light-Vorschrift` and set `FMVSS 517108`; save. The source does not establish that this creates cornering light capability on every headlamp/BCM combination. Confirm the lighting is legal and test at low speed in a safe, stationary test area; restore the recorded value if the lamps act incorrectly.

[↑ Topic](#lighting-and-visibility) · [Contents](#contents)

### Tweak 20

**DRL deactivation with handbrake**

**Purpose:** Switches DRLs off when the handbrake is applied.

**Procedure:** With ignition on, open **09 – Central Electrics → Security Access – 16**, enter `31347`, then **Adaptation – 10**. Select `Daytime running lights-Tagfahrlicht Dauerfahrlicht bei Handbremse abschalten` and set `active`; save. Verify the DRLs go off with the parking brake applied and come on again when released. If the channel is absent, stop.

[↑ Topic](#lighting-and-visibility) · [Contents](#contents)

### Tweak 21

**DRL on/off via display**

**Purpose:** Adds a display setting to enable/disable DRLs on supported infotainment. The source explicitly says to check local regulations and inspection requirements.

**Procedure:** First check local regulations, because the menu can let the driver turn off required daytime lights. With ignition on, open **09 – Central Electrics → Security Access – 16**, enter `31347`, then **Adaptation – 10**. Select `Daytime running lights—Tagfahrlicht—Activation possible via BAP or control sequence`, set `active` and save. Restart the infotainment and check the DRL option in its vehicle-lighting menu. This report is for Amundsen/Columbus; do not assume the menu is available on Swing.

[↑ Topic](#lighting-and-visibility) · [Contents](#contents)

### Tweak 22

**Flash mode lights during emergency braking**

**Purpose:** Flashes brake/indicator lights during emergency braking.

**Procedure:** With ignition on, open **09 – Central Electrics → Security Access – 16**, enter `31347`, then **Adaptation – 10**. Select `Aussenlicht_Blinker – Emergency alert blinken` and set `Active`; save. The source lists an alternative long-coding path at **09 → Coding – 07 → Long Coding Helper → Byte 16**, Bits 1 (brake lamps) and 2 (indicators), but do not use both methods. Check the local legal requirements and do not test emergency flashing on public roads.

[↑ Topic](#lighting-and-visibility) · [Contents](#contents)

### Tweak 23

**Flashing headlights with fog lights**

**Purpose:** Allows fog lamps to operate together with high beam.

**Procedure:** On vehicles with the source’s fog-lamp outputs, open **09 – Central Electrics → Security Access – 16**, enter `31347`, then **Adaptation – 10**. Set `Leuchte12NL LB45-Lichtfunktion B 12` = `Lichthupe generell` and `Leuchte13NL RB5-Lichtfunktion B 13` = `Lichthupe generell`; save both. If cornering-light or fog-DRL coding already uses these channels, the source warns additional lines are needed. Do not overwrite an existing function; restore the original channel if high-beam flash or fog-lamp behavior changes unexpectedly.

[↑ Topic](#lighting-and-visibility) · [Contents](#contents)

### Tweak 24

**Rear lights with DRL**

**Purpose:** Turns on rear lights together with daytime running lights (Scandinavian DRL behavior).

**Procedure:** Simpler method, reported for all tail-lamp types: **09 – Central Electrics → Security Access – 16 (`31347`) → Adaptation – 10**, select `Daytime running lights—Tagfahrlicht—Dauerfahrlicht activated in addition to parking lights`, set `active`, and save. This may also illuminate the instrument panel. The alternative method is specific to halogen tail lamps and uses eight separate `Leuchte20BR`–`Leuchte21BR` output adaptations; do not apply that method to LED lamps or without matching the lamp channels. Verify rear and dashboard lights while parked.

[↑ Topic](#lighting-and-visibility) · [Contents](#contents)

### Tweak 25

**Fog lights as DRL**

**Purpose:** Uses fog lights as daytime running lights.

**Procedure:** With ignition on, open **09 – Central Electrics → Security Access – 16**, enter `31347`, then **Adaptation – 10**. Set `Leuchte12NL LB45-Lichtfunktion B 12` = `Daytime running lights` and `Leuchte13NL RB5-Lichtfunktion B 13` = `Daytime running lights`; save. This assigns the fog-light outputs as DRLs and is only suitable if those exact channels correspond to factory fog lamps. Check local lighting rules and confirm normal fog-light operation remains correct.

[↑ Topic](#lighting-and-visibility) · [Contents](#contents)

### Tweak 26

**US turn signal**

**Purpose:** Configures US-style indicator behavior; source notes multiple coding lines.

**Procedure:** This is a multi-channel lighting change. With ignition on, open **09 – Central Electrics → Security Access – 16 (`31347`) → Adaptation – 10**. Front left `Leuchte 0 BLK VL B36-Lichtfunktion C 0` and front right `Leuchte1BLK VRB20-Lichtfunktion C 1` = `Standlicht allgemein (Schlusslicht; Positionslicht; Begrenzungslicht)`. Optional DRL combination: set each matching `Lichtfunktion D 0/D 1` to `Daytime running lights`. Set each `Dimmwert CD 0/CD 1` between `0` and `100` (source default 30). Do not apply the source's extra dark-phase channels unless you specifically intend indicators to extinguish during the signal. Check that indicator color, brightness and flash behavior meet local rules. Save each original value and abort if the channel labels differ.

[↑ Topic](#lighting-and-visibility) · [Contents](#contents)

### Tweak 27

**Window operation with ignition off**

**Purpose:** Allows windows to be operated with ignition off and a door open.

**Procedure:** Open 09 → Security Access 31347 → Adaptation. Set `Access control 2—Disable FH follow-up for Class 15` to active and `Access control 2—Cancel FH access follow-up when door opens` to not active.

[↑ Topic](#doors-windows-and-mirrors) · [Contents](#contents)

### Tweak 28

**Automatic door locking**

**Purpose:** Locks doors automatically from approximately 15 km/h.

**Procedure:** With ignition on, open **09 – Central Electrics → Coding – 07 → Long Coding Helper → module 0 → Byte 0**. Enable **Bit 4**, labelled `Auto-Lock (Automatic Locking above 15 km/h)`, then save. Check the doors lock only after the car starts moving and all doors can still be unlocked normally. If the bit label differs, stop.

[↑ Topic](#doors-windows-and-mirrors) · [Contents](#contents)

### Tweak 29

**Automatic door unlocking after 30 seconds**

**Purpose:** Re-lock/unlock behavior when the vehicle has been unlocked but no door is opened within 30 seconds (see source wording and exact behavior).

**Procedure:** Open 09 → Coding → module 0 → Long Coding Helper. In Byte 4, uncheck Bit 5, `Central Locking Re-locking (after 30 seconds) active`.

[↑ Topic](#doors-windows-and-mirrors) · [Contents](#contents)

### Tweak 30

**Automatic door unlocking**

**Purpose:** Unlocks doors when the ignition key is removed.

**Procedure:** Open 09 → Coding → module 0 → Long Coding Helper. In Byte 0, check Bit 3, `Auto-Unlock (Unlocking when Removing the Ignition Key)`.

[↑ Topic](#doors-windows-and-mirrors) · [Contents](#contents)

### Tweak 31

**Automatic door unlocking with DSG in P**

**Purpose:** Unlocks doors when the DSG selector is moved to Park.

**Procedure:** This source recipe is for DSG vehicles and uses the NAR-market channel. With ignition on, open **09 – Central Electrics → Security Access – 16**, enter `31347`, then **Adaptation – 10**. Select `Access control – Autounlock NAR`, set `active`, and save. Confirm the car is stationary and in P before checking that the locks release. Do not apply to a manual transmission or assume the NAR channel is appropriate for the EU Fabia; if absent, leave unchanged.

[↑ Topic](#doors-windows-and-mirrors) · [Contents](#contents)

### Tweak 32

**Automatic window closure when locked**

**Purpose:** Closes windows when locking and adds a door-settings menu option on supported vehicles.

**Procedure:** Requires compatible window controllers and one-touch window operation. With ignition on, open **09 – Central Electrics → Security Access – 16**, enter `31347`, then **Adaptation – 10**. Set `ZV Komfort Fensterheber – Komfortschliessen Brasilien` = `active` and `ZV Komfort Fensterheber – BAP Komfortschliessen Brasilien` = `active`; save both. Check for the door/infotainment menu option, then test remote close while standing beside the car, keeping people and objects clear. Restore the old values if operation is unexpected.

[↑ Topic](#doors-windows-and-mirrors) · [Contents](#contents)

### Tweak 33

**Automatically folding mirrors**

**Purpose:** Folds mirrors on vehicle lock; requires electrically folding mirrors.

**Procedure:** ANKK-Vagcom documents this on a 2015 Fabia NJ with example door modules `5Q0 959 592 A` (passenger) and `5Q0 959 593 A` (driver); it is not demonstrated for facelift MY2021. Requires factory electrically folding mirrors and matching door modules. In 52 – Passenger Door → Coding → Long Coding Helper, Byte 4 Bit 6 = `Comfort Mirror Folding active`; repeat in 42 – Driver Door. Then in 09 – Central Electrics → Security Access `31347` → Adaptation, set `(23)-Access control 2-Funk Spiegelanklappen` = `active` and `(26)-Access control 2-Menuesteuerung Funk Spiegel anklappen` = `active`. Only proceed if listed modules/channels match; save original coding first.

[↑ Topic](#doors-windows-and-mirrors) · [Contents](#contents)

### Tweak 34

**Mirror folding with remote control**

**Purpose:** Adds/sets mirror folding via remote locking; requires folding-mirror equipment.

**Procedure:** Requires power-folding mirrors. Open **09 – Central Electrics** → Security Access `31347` → Adaptation → `Access Control 2-Funk Spiegelanklappung Modus`. Select hold-to-fold (default comfort operation) or brief-press folding (lock command), then confirm.

[↑ Topic](#doors-windows-and-mirrors) · [Contents](#contents)

### Tweak 35

**Door lock/unlock confirmation (beep/horn)**

**Purpose:** Enables audible lock/unlock confirmation using alarm beep or horn.

**Procedure:** ANKK Fabia NJ documentation uses Controller 09 → Security Access `31347` → Adaptation. Set `(1)-Acknowledgement signals-Akustische Rueckmeldung entriegeln` = `Yes`, `(2)-Acknowledgement signals-Akustische Rueckmeldung verriegeln` = `Yes`, `(8)-Acknowledgement signals-Akustische Rueckmeldung global` = `active`, and `Menuesteuerung akustische Rueckmeldung` = `active`. Choose a feedback duration only if that channel is present. The source separately names `Akustische Rueckmeldung Signalhorn` for horn confirmation on cars without alarm equipment. Check local requirements and confirm the exact channel names on the installed BCM before coding.

[↑ Topic](#doors-windows-and-mirrors) · [Contents](#contents)

### Tweak 36

**Programming a Remote Control**

**Purpose:** Pairs a remote control with central locking; read the article warning and ensure all intended remotes are available.

**Procedure:** Source procedure for a conventional remote key only. It does **not** pair an immobilizer/transponder key and does not apply to KESSY/Address 05. With ignition on and all existing/new remotes present, open **09 – Central Electrics → Adaptation – 10 → Channel 01 (`Remote Control Adaptation`)**. Enter the total number of remotes to retain, press **Test**, then **Save**. Within 15 seconds, press Unlock on each remote for at least one second; hazard lamps confirm each. Program every remote in the same session, up to seven. If the channel is unavailable or Test/Save is disabled, stop and use the correct workshop procedure.

[↑ Topic](#doors-windows-and-mirrors) · [Contents](#contents)

### Tweak 37

**Resetting the Remote Controls**

**Purpose:** Resets remotes paired to the vehicle; source warns that all remotes will be affected.

**Procedure:** Destructive reset: it erases every paired remote. Do not do this unless all remotes are available for immediate re-pairing. Does not apply to KESSY/Address 05. With ignition on, open **09 – Central Electrics → Adaptation – 10 → Channel 00**, set the value to `0`, then save. Immediately program all remotes using tweak 36. If you cannot complete pairing in the same session, do not perform this reset.

[↑ Topic](#doors-windows-and-mirrors) · [Contents](#contents)

### Tweak 38

**Wiper position menu on screen**

**Purpose:** Adds the wiper service/replacement position to the display menu.

**Procedure:** Open 09 → Security Access 31347 → Adaptation. Set `Windshield wiper-Menuesteuerung Frontwischer` to active. Alternative without coding: ignition off, hold the wiper stalk down until the service position.

[↑ Topic](#wipers-and-rain-functions) · [Contents](#contents)

### Tweak 39

**Wipers on key removal**

**Purpose:** Configures whether wipers stop immediately when the key is removed or return to their resting position.

**Procedure:** Open 09 → Security Access 31347 → Adaptation → `Windshield wiper-Wischer stop bei KL15 aus`. Choose active to stop where they are, or inactive to return to park position.

[↑ Topic](#wipers-and-rain-functions) · [Contents](#contents)

### Tweak 40

**Deactivate rear wiper when reversing**

**Purpose:** Changes rear-wiper behavior when reverse is selected.

**Procedure:** With ignition on, open **09 – Central Electrics → Security Access – 16**, enter `31347`, then **Adaptation – 10**. Select `Rear Window Wiper-Traenenwischen Heck`; set `not active` to disable the rear wipe when reverse is selected, or `active` to restore it, then save. The source also gives **09 → Coding – 07 → Long Coding Helper → Byte 14 → Bit 3**, `Comfort Function for Rear Wiper active`, as an alternative. Use one method only and only if the channel/bit label matches. Check operation while parked.

[↑ Topic](#wipers-and-rain-functions) · [Contents](#contents)

### Tweak 41

**Tear Wiping**

**Purpose:** Adds an extra wipe after using the windscreen washer to clear remaining water.

**Procedure:** Controller 09 → Adaptation – 10 → `(15)-Windshield wiper-Traenenwischen Front Status` = `Active` (forum default: Not Active). The forum also reports an alternative long-coding method, Byte 14 Bit 4, which did not work for its author.

[↑ Topic](#wipers-and-rain-functions) · [Contents](#contents)

### Tweak 42

**Brake disc drying**

**Purpose:** Adjusts brake-disc drying intensity, intended to reduce wet-weather braking noise/response variation.

**Procedure:** Open 03 → Security Access 40304 → Adaptation → `brake disc drying`. Choose not activated, low, medium, or high.

[↑ Topic](#driving-braking-and-vehicle-behavior) · [Contents](#contents)

### Tweak 43

**Electronic differential lock (XDS)**

**Purpose:** Adjusts XDS behavior; this is a brake-based traction/stability function.

**Procedure:** Open 03 → Security Access 20103 → Adaptation → `Expanded electronic differential lock`. Choose Standard, Weak, Medium, or Strong.

[↑ Topic](#driving-braking-and-vehicle-behavior) · [Contents](#contents)

### Tweak 44

**Hill Start Assist**

**Purpose:** Adjusts Hill Start Assist behavior.

**Procedure:** On a car with Hill Start Assist already enabled, open **03 – ABS Brakes → Adaptation – 10** and find `Hill Start Assistant`. Record the stored value. The Fabia NJ source lists `Normal`, `Early` and `Late` and specifies no Security Access code for this adaptation. Check support on your controller. The separate Hill Hold activation is covered in F10.

[↑ Topic](#driving-braking-and-vehicle-behavior) · [Contents](#contents)

### Tweak 45

**Increase gas pedal sensitivity**

**Purpose:** May alter perceived accelerator response. The published channel controls driving profile switchover and its effect can depend on equipment. VCDS does not use this channel to increase engine power.

**Procedure:** Open 44 → Security Access 19249 → Adaptation → `Driving profile switchover`; choose `directly: controlled by threshold value`.

[↑ Topic](#driving-braking-and-vehicle-behavior) · [Contents](#contents)

### Tweak 46

**Modifying power steering hardness**

**Purpose:** Selects softer/Comfort or firmer/Dynamic steering assistance settings.

**Procedure:** Do not use if the car has driving-mode selection. Open 44 → Security Access 19249 → Adaptation → `Characteristic curve of steering assistance`; choose Comfort or Dynamic.

[↑ Topic](#driving-braking-and-vehicle-behavior) · [Contents](#contents)

### Tweak 47

**Start/Stop deactivation**

**Purpose:** Disables Start/Stop through coding; the exact coding lines depend on vehicle configuration.

**Procedure:** The source states that its Start/Stop methods no longer work on gateway reference `AA` after 2019, so this is not recommended for a MY2021 Fabia unless the exact gateway dataset is confirmed. If (and only if) the controller exposes the channel and a technician confirms applicability, open **19 – CAN Gateway → Adaptation – 10 → `Start/Stop voltage limit`** and set `12` (published default `7.6 V`). Another published method sets both `Start/Stopp Auntemperaturvorgabe-Minimaltemperatur` and `...Maximaltemperatur` to `50`; it alters temperature thresholds and is not recommended. Do not write either value on this MY2021 car without verifying the exact gateway. Prefer the factory Start/Stop switch.

[↑ Topic](#driving-braking-and-vehicle-behavior) · [Contents](#contents)

### Tweak 48

**Radar deactivation speed (or reversing camera)**

**Purpose:** Sets the speed at which parking radar and/or rear camera deactivate.

**Procedure:** Module 10 – Parking Assistance → Adaptation → `Switch-off speed for parking assist`; choose 0–15 km/h and confirm.

[↑ Topic](#driving-braking-and-vehicle-behavior) · [Contents](#contents)

### Tweak 49

**Change warning thresholds for icy conditions**

**Purpose:** Sets the outside-temperature threshold for the ice-risk warning.

**Procedure:** Open 17 → Security Access 20103 → Adaptation. Set the entry threshold channel (source default 4°C) and exit threshold channel (default 6°C) to the desired temperatures.

[↑ Topic](#dashboard-alerts-and-convenience) · [Contents](#contents)

### Tweak 50

**Comfort turn signal**

**Purpose:** Sets the number of flashes for lane-change/comfort indicators.

**Procedure:** Open 09 → Security Access 31347 → Adaptation → `Turn signal control-Komfortblinken Blinkzyklen`. Choose 3 or 5. If unchanged, source suggests MIB Menu → Settings → Factory settings → Lighting; this resets lighting settings.

[↑ Topic](#dashboard-alerts-and-convenience) · [Contents](#contents)

### Tweak 51

**Correction of OBD consumption display**

**Purpose:** Adjusts the onboard-computer fuel-consumption display calibration.

**Procedure:** Open 17 → Adaptation → `Display correction of consumptions and operating range`. Set correction 85–115% (base 100). Formula: actual ÷ displayed × 100; e.g., 6.3 ÷ 5.9 × 100 ≈ 107.

[↑ Topic](#dashboard-alerts-and-convenience) · [Contents](#contents)

### Tweak 52

**Deactivate open door alarm with ignition**

**Purpose:** Disables the warning triggered by opening a door with ignition on (source describes selector position P).

**Procedure:** With ignition on, open **17 – Instruments → Adaptation – 10**. Select `Ignition active message` / `Message ignition active trigger`, then set the value to `tbd`, `No display` or `Aucun affichage` as offered and save. Confirm the warning no longer appears when opening a door with ignition on. This suppresses a reminder; it does not change gear interlocks. Restore the original value to re-enable it.

[↑ Topic](#dashboard-alerts-and-convenience) · [Contents](#contents)

### Tweak 53

**Deactivate parking aid activation beep**

**Purpose:** Disables the beep when reverse is selected or parking aid is activated manually.

**Procedure:** With ignition on, open **10 – Parking Assistance → Security Access – 16**, enter `71679`, then **Adaptation – 10**. Select `Park assist activation tone` / `Tonalité d’activation de l’aide au stationnement` / `Aktivierungston für Einparkhilfe`, set `Off`, and save. Test the parking aid carefully while stationary. This mutes the activation tone only; it does not disable obstacle warnings. If you want the warning tones retained, do not apply this tweak.

[↑ Topic](#dashboard-alerts-and-convenience) · [Contents](#contents)

### Tweak 54

**Delete belt alarm**

**Purpose:** Suppresses the seat-belt audible warning and instrument warning lamp. This affects a safety reminder; retain seat-belt use and check legal requirements.

**Procedure:** The source method: 17 → Coding → Long Coding Helper → Byte 0, Bits 2–4: choose Seat Belt Warning inactive. Alternative: Adaptation → Security Access 20103 → `Deactivate Seat belt warning` = Yes. This removes a safety reminder; always wear a belt.

[↑ Topic](#dashboard-alerts-and-convenience) · [Contents](#contents)

### Tweak 55

**Disable horn without ignition**

**Purpose:** Enables/disables horn operation with ignition off.

**Procedure:** With ignition on, open **09 – Central Electrics → Security Access – 16**, enter `31347`, then **Adaptation – 10**. Select `Additional Functions – Signalhorn ohne KL 15`; choose `not active` to disable the horn with ignition off, or `active` to restore it, then save. Verify only while parked and without sounding the horn unnecessarily. If the channel is absent, stop.

[↑ Topic](#dashboard-alerts-and-convenience) · [Contents](#contents)

### Tweak 56

**Disable parking-assist audio reduction**

**Purpose:** Prevents audio volume reduction when reverse/parking aid is active.

**Procedure:** With ignition on, open **10 – Parking Assistance → Security Access – 16**, enter `71679`, then **Adaptation – 10**. Select `Audio Attenuation Request` / `Demande réduction audio` / `Anforderung Audioabsenkung`, set `Off`, and save. Check the infotainment volume with the parking sensors active at standstill. This prevents automatic audio ducking; confirm parking warnings remain audible enough, or restore the original value.

[↑ Topic](#dashboard-alerts-and-convenience) · [Contents](#contents)

### Tweak 57

**Needle check**

**Purpose:** Activates instrument-needle sweep at startup.

**Procedure:** Open 17 → Coding → Long Coding Helper → Byte 1, Bit 0: enable `Gauge Test/Needle Sweep`.

[↑ Topic](#dashboard-alerts-and-convenience) · [Contents](#contents)

### Tweak 58

**Oil temperature on OBD**

**Purpose:** Displays engine-oil temperature in the onboard computer.

**Procedure:** Open **17 – Instruments → Coding – 07 → Long Coding Helper → Byte 10**. Enable **Bit 1** if VCDS labels it `Display Oil Temperature` and the car provides a valid temperature signal. The published NJ procedure specifies no Security Access code. This option displays temperature in the cluster. See the [oil diagnostics guide](Guia_Avanzada_VCDS_Fabia_NJ_MY2021.md#aceite-y-temperaturas) for the oil level and service interval data.

[↑ Topic](#dashboard-alerts-and-convenience) · [Contents](#contents)

### Tweak 59

**Refuel quantity display on OBD**

**Purpose:** Displays estimated fuel quantity needed to fill the tank.

**Procedure:** Open **17 – Instruments** → Coding → Long Coding Helper → Byte 10, enable Bit 4 (`Refuel quantity` / range-to-refuel display). The forum identifies this bit as disabled by default.

[↑ Topic](#dashboard-alerts-and-convenience) · [Contents](#contents)

### Tweak 60

**Lap Timer**

**Purpose:** Adds a stopwatch to the onboard computer; source says it is for vehicles with a color OBD display.

**Procedure:** Open **17 – Instruments** → Coding → Long Coding Helper → Byte 1, enable Bit 3 (`Lap Timer active`).

[↑ Topic](#dashboard-alerts-and-convenience) · [Contents](#contents)

### Tweak 61

**Automatic interior-light fade**

**Purpose:** Makes interior lights (door handles, dashboard, centre console) fade in/out instead of switching abruptly.

**Procedure:** Open **09 – Central Electrics** → Security Access `31347` → Adaptation → `Interior lighting-KL58 Einschalten mit Rampe` = `active`.

[↑ Topic](#other) · [Contents](#contents)

### Additional community findings: BRISKODA and other sources

These entries were not present as distinct options in the original 61-item VAG Coding list. They are community-reported and may depend on lamp hardware, control-unit dataset, market and trim. The standard workflow above applies to these entries too: record the original values, apply one change at a time, and restore them if the result is unexpected. A procedure based on a different model year or market is a candidate until the exact labels and hardware are confirmed on the car.

#### Forum 01

**Key-left-in-ignition chime**

**What it does:** Carista lists a chime/ding when the key is left in the ignition. The forum gives no VCDS or OBDeleven adaptation channel for this feature, so this is not a verified coding recipe. Check whether the option is exposed in the Carista app for the exact vehicle before applying it.

[↑ Topic](#community-additions-index) · [Contents](#contents)

#### Forum 02

**Adjust automatic-light sensitivity**

**What it does:** Makes the Auto Light sensitivity adjustment available in the radio settings; the forum says Light Assist must be fitted.

**VCDS path:** 09 – Central Electrics → Adaptation – 10 → `Assistance_lighting_sensitivity_adjustable` = `Present` / `available` (forum says default is Not Present / not available). Confirm the option appears in the infotainment settings after coding.

[↑ Topic](#community-additions-index) · [Contents](#contents)

#### Forum 03

**Dim LED DRLs with indicators**

**What it does:** Changes the corresponding LED DRL function while the left or right indicator is flashing.

**VCDS path:** 09 – Central Electrics → Adaptation. Left: `Leuchte2SL VLB22` → `Lichtfunktion C 2` = `BlinkenlinksRampe` (forum default: `Blinken links aktiv`). Right: `Leuchte3SL VRB36` → `Lichtfunktion C 3` = `BlinkenrechtsRampe` (forum default: `Blinken rechts aktiv`). Confirm the labels and lamp setup on the actual car before writing.

[↑ Topic](#community-additions-index) · [Contents](#contents)

#### Forum 04

**Coming/Leaving Home using DRLs, without fog lamps**

**What it does:** Uses DRL lamp channels for Coming Home/Leaving Home when the car has no fog lamps.

**VCDS path:** 09 – Central Electrics → Adaptation. Left channel `Leuchte 6 ABL LB44`: set `Lichtfunktion C6` to `Coming Home / Leaving Home aktiv`, `Dimmwert C6` to `0`, and `Dimming direction CD6` to `minimize`. Right channel `Leuchte 7 ABL RB5`: set `Lichtfunktion C7` to Coming/Leaving Home active, `Dimmwert C7` to `0`, and `Dimming direction CD7` to `minimize`. The forum warns that if low beams flicker, use the `Leuchte 12NL LB40` / `Leuchte 13NL RB3` channels instead.

[↑ Topic](#community-additions-index) · [Contents](#contents)

#### Forum 05

**Coming/Leaving Home without a light sensor**

**What it does:** Uses multiple exterior-light outputs to provide approach lighting when no light sensor is fitted.

**VCDS path:** Controller 09 → Security Access `31347` → Adaptation. The forum lists these channel/function/dimming values:

- `Leuchte2SL`: `Lichtfunktion G2` = `Umfeldbeleuchtung`; `Dimmwert GH2` = `10`.
- `Leuchte3SL`: `Lichtfunktion G3` = `Umfeldbeleuchtung`; `Dimmwert GH3` = `10`.
- `Leuchte4TFL`: `Lichtfunktion E4` = `Umfeldbeleuchtung`; `Dimmwert EF4` = `127`.
- `Leuchte5TFL`: `Lichtfunktion E5` = `Umfeldbeleuchtung`; `Dimmwert EF5` = `127`.
- `Leuchte20BR`: `Lichtfunktion E20` = `Umfeldbeleuchtung`; `Dimmwert EF20` = `18`.
- `Leuchte21BR`: `Lichtfunktion E21` = `Umfeldbeleuchtung`; `Dimmwert EF21` = `18`.
- `Leuchte23SL`: `Lichtfunktion C23` = `Umfeldbeleuchtung`; `Dimmwert CD23` = `100`.
- `Leuchte24SL`: `Lichtfunktion C24` = `Umfeldbeleuchtung`; `Dimmwert CD24` = `100`.
- `Leuchte25KZL`: `Lichtfunktion B25` = `Umfeldbeleuchtung`.

Channel naming varies with lamp/controller configuration. Verify every output and function before changing it; these settings affect multiple exterior lamps.

[↑ Topic](#community-additions-index) · [Contents](#contents)

#### Forum 06

**Dim number-plate lamps when boot is open**

**What it does:** Sets the number-plate light brightness while the boot is open.

**VCDS path:** Controller 09 → Security Access `31347` → Adaptation → `Leuchte25KZL HA60`. Set `Lichtfunktion E 25` = `Heckdeckel Offen`; `Dimming_Direction_EF_25` = `minimize`; set `Dimming_EF_25` to the desired brightness (forum example: 10%; default 0%, range stated as 0–100%).

[↑ Topic](#community-additions-index) · [Contents](#contents)

#### Forum 07

**Amber mirror indicators with interior lighting**

**What it does:** Runs the amber mirror indicator lamps with the interior-light function.

**VCDS path:** Controller 09 → Security Access `31347` → Adaptation. For `Leuchte16BLK SLC11`, set `Light_Function_G_16` = `Innenlicht` and `Dimming_GH_16` = `100%`. For `Leuchte17BLK SR A72`, set `Light_Function_G_17` = `Innenlicht` and `Dimming_GH_17` = `100%`. Confirm the car has the corresponding mirror lamps and channel labels.

[↑ Topic](#community-additions-index) · [Contents](#contents)

#### Forum 08

**Parking sensor trajectory display**

**What it does:** Enables the vehicle-path/trajectory graphic in the optical parking display.

**VCDS path:** Module 10 – Park/Steer Assist → Coding – 07 → Long Coding. In Byte 1, enable Bit 4 (`Limited Operation active`) and Bit 5 (`Vehicle Path Display active`). Requires compatible parking-assistance equipment and infotainment.

[↑ Topic](#community-additions-index) · [Contents](#contents)

#### Forum 09

**Rear-window tear wipe**

**What it does:** Adds a wipe after using the rear-window washer. This is separate from the current front-screen Tear Wiping tweak.

**VCDS path:** Controller 09 → Adaptation – 10 → `(4)-Rear Window Wiper-Traenenwischen Heck` = `Active` (forum default: Not Active).

[↑ Topic](#community-additions-index) · [Contents](#contents)

#### Forum 10

**Enable Hill Hold Control**

**What it does:** The forum gives an enable coding separate from adjusting Hill Start Assist timing/intensity in the existing list. The author reports that availability is inconsistent between cars.

**VCDS path:** Module 03 – Brakes → Coding → Byte 22, Bit 0 = enabled. The forum reports temporary warning messages can appear; cycle ignition off, remove the key, then restart. If faults remain, revert the coding. Verify the car's equipment and controller support before attempting.

[↑ Topic](#community-additions-index) · [Contents](#contents)

#### Forum 11

**Fog-lamp coding after retrofit**

**What it does:** Configures fog-lamp outputs after physical fog lamps have been retrofitted; this requires the hardware and correct wiring.

**VCDS path:** Controller 09 → Adaptation. For `Leuchte12NL LB40`, change load type from `Nicht Aktiv` to `Allgemein Scheinwerfer`, set `Lichtfunktion A12` to `Nebellicht Links`, and raise `Dimming AB 12` from 0 to 100. For `Leuchte13NL RB3`, change load type from `Nicht Aktiv` to `Allgemein Scheinwerfer`, set `Lichtfunktion A13` to `Nebellicht Rechts`, and raise `Dimming AB 13` from 0 to 100. Confirm pinout, lamp type and output mapping before coding; retrofit coding alone does not install or wire the lamps.

[↑ Topic](#community-additions-index) · [Contents](#contents)

#### Forum 12

**Show Climatronic fan speed in Auto mode**

**What it does:** Displays the blower speed while automatic climate control is active. Requires address 08 (Climatronic/Auto HVAC); this is not available on cars with only manual air conditioning.

**VCDS path:** Address 08 – Auto HVAC → Coding – 07 → Long Coding Helper → Byte 8 → enable Bit 0, labelled `Blower Display in Auto Operation active`. The source's exact applicability to each BCM/HVAC software variant, including MY2021, has not been independently demonstrated. Record the original coding and confirm the label appears on your controller before changing it.

[↑ Topic](#community-additions-index) · [Contents](#contents)

#### Forum 13

**Lower passenger mirror in reverse**

**What it does:** Tilts the passenger-side mirror down when reverse is selected so the driver can see the kerb. The source says the mirror selector must be set to `R`; it also requires the mirror position-memory function and a compatible infotainment setting.

**VCDS path:** Controller 52 – Passenger Door → Coding – 07 → Long Coding Helper → Byte 4: enable Bit 2 (`Reverse Gear Mirror Dipping active`) and Bit 3 (`Position Memory for Reverse Gear Mirror Dipping active`). This is the procedure published for a 2015 Fabia NJ and illustrated with a `5Q0 959 592 A` module. It is not validated on facelift MY2021. Do not assume the bits or prerequisites match your door controller; check its own label and original coding first.

[↑ Topic](#community-additions-index) · [Contents](#contents)

#### Forum 14

**Add selectable ESC Sport / ESC mode**

**What it may do:** A Fabia III owner reports enabling settings that allow selection between Active, ESC Sport and ESC Off. A separate 2016 Fabia III coding guide describes two alternatives in Module 03 – ABS, Long Coding, Byte 22: `E7` for “ESC Sport + ASR off” or `E3` for “ESC Sport + ESC Off” (the guide gives `CB` as the original value). This makes a three-choice menu plausible for this Fabia, but remains community evidence rather than a confirmed procedure for this car.

**ASR vs ESC:** ASR (traction control) limits drive-wheel spin during acceleration, mainly by reducing engine torque and, depending on the system, braking a slipping wheel. ESC (electronic stability control) compares the vehicle’s actual movement with the driver’s intended direction and can brake individual wheels and reduce engine torque to help correct a skid. Therefore, `ASR off` is not the same as `ESC off`: in the reported menu configuration, ASR can be disabled while ESC remains active; `ESC Sport` reduces stability-control intervention, while `ESC Off` disables it (and may also disable ASR, depending on the controller/menu variant).

**Menu expectation:** This may expand the ESC choices currently shown in the car, but the sources do not establish that every Swing/menu version will display exactly a third option alongside the current On and Off choices. Depending on the coding variant, the extra choice may be ESC Sport, ASR Off, or ESC Off, and the behavior/menu labels can differ. Treat it as a candidate to inspect, not as a ready-to-apply instruction.

**Compatibility check:** Before changing anything, save the original ABS coding and check the exact controller part number, software and Long Coding Helper labels. The user's scan showed Byte 22 = `CB` on an ESP9.0i controller; that matching default alone does not establish that `E7` or `E3` is supported on this MY2021 car. Other BRISKODA threads describe different coding families and interfaces: a Golf/Octavia example changes Byte 29 from `02` to `09` for a button/MFD/menu configuration, while Yeti examples use older ESP MK60EC1 coding and report module-specific rejection or behavior. Those values and procedures must not be transferred to the Fabia. An Octavia discussion also reports ESC/traction intervention returning above 60 mph, but does not establish a speed-threshold tweak for the Fabia. ESC/ASR settings alter stability-control intervention. Do not select ESC Off for normal road use; revert immediately if the controller rejects the coding or warning lamps/faults remain.

[↑ Topic](#community-additions-index) · [Contents](#contents)

#### Forum 15

**Register a replacement battery**

**What it does:** Updates the battery data used by the vehicle's energy-management/charging system after replacing the 12 V battery. A Fabia III owner reports doing this through OBDeleven; the equivalent controller path is generally Address 19 – CAN Gateway → Adaptation, but channel names and availability vary by controller/software.

**Procedure:** Connect with VCDS or OBDeleven and open Address 19 – CAN Gateway → Adaptation. Locate the battery adaptation channels (OBDeleven groups them as `Battery Adaptations`). Enter the replacement battery's actual rated capacity (Ah), manufacturer, serial number and technology (`EFB`, `AGM`/`Fleece`, or `Wet`, as appropriate). Save each accepted value. Do not copy example values from forum posts. If replacing like-for-like, retain the correct capacity and technology and update the serial number as required by the controller; if capacity or chemistry changes, update those fields to match the fitted battery. Ross-Tech documents that UDS Gateway channel labels vary and can expose these fields individually.

**When to do it:** Forum advice differs on whether registration is essential after an identical like-for-like replacement. It is particularly important to enter the correct chemistry and capacity when either changes; some Fabia owners recommend registering even a like-for-like battery to refresh the energy-management record. Confirm the new battery is the correct stop/start type for the vehicle. If Address 19 does not expose battery channels, do not guess another module or coding value.

See [maintenance with VCDS](Guia_Avanzada_VCDS_Fabia_NJ_MY2021.md#mantenimiento-con-vcds) for common UDS channel IDs and access requirements.

[↑ Topic](#community-additions-index) · [Contents](#contents)

#### Forum 16

**Rear window heater timer**

**Procedure:** Open **09 – Central Electrics → Adaptation – 10** and search for `Window heater` or `Heckscheibenheizung Zeitwert`. Record the stored time and unit. If the matching channel is available and the controller reports the timeout in seconds, enter the desired duration within the range shown and save it. Time a normal heating cycle to check the result. Restore the recorded value if the behavior is unexpected.

**Access and compatibility:** Wirer shows `600 s` in a 2016 NJ and warns that later models may behave differently. The PQ26 community reference lists **`31347`** for this adaptation. The code, scaling and timer behavior remain unverified on this MY2021 BCM.

[↑ Topic](#community-additions-index) · [Contents](#contents)

#### Forum 17

**Acceleration display candidate**

**Where to check:** Open **17 – Instruments → Coding – 07 → Long Coding Helper** and inspect **Byte 10, Bit 2** for `Display Acceleration`. Wirer shows that label on a pre-facelift `6V0 920 740 A` cluster. There is no documented access code for this inspection.

**Evidence:** The screenshot shows the bit set. It provides no functional demonstration of a Fabia acceleration display, so this is a label to verify on the installed cluster. For a live reading, search for `longitudinal acceleration` and `lateral acceleration` in the ABS measuring values if the controller exposes them.

[↑ Topic](#community-additions-index) · [Contents](#contents)

## Notes

All tweak navigation is internal to this file; it contains no outgoing web links. Several procedures use translated channel names, and support varies by software version. For an entry with a general procedure, the source text did not expose a verifiable exact coding label during extraction.

### Forum comparison

The BRISKODA post (originally posted in April 2021 and edited July 2021) is community-sourced, not an official Skoda procedure. It repeats several existing items: needle staging, lap timer, refuel quantity, Bolero startup logo, wiper service position, rear-wiper behavior in reverse, door auto-lock/unlock, lock/unlock chirp, seat-belt warning, cornering lights, and Hill Hold Assist (the existing list covers adjustment; the forum separately reports enabling it). Start/Stop is already listed; the forum contributes an alternative long-coding method rather than a new feature.

The thread says long-press window opening does not work on this Fabia design. It also reports Hill Hold availability as inconsistent between cars. Treat all community coding values as configuration-specific and verify them on the vehicle.





