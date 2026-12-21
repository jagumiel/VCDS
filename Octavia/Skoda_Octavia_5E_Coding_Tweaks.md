# Škoda Octavia III 5E · VCDS field guide

[Octavia home](README.md) · [Compatibility](COMPATIBILITY.md) · [Diagnóstico en español](Advanced_VCDS_Diagnostics.md) · [Wirer projects](Retrofit_Candidates_Wirer.md) · [Source notes](SOURCES.md)

**2017 Like Liftback, 1.0 TSI DSG.** See the [vehicle assessment](COMPATIBILITY.md) and [illustrated session record](VALIDATION.md) before choosing among the 97 procedures and 17 read-only checks. The [guide labels](COMPATIBILITY.md#reading-the-guide) describe equipment requirements. The session record distinguishes observed fields from verified results.

## Contents

[Instruments and trip computer](#instruments-and-trip-computer) · [Climatronic and comfort](#climatronic-and-comfort) · [Folding mirrors and windows](#folding-mirrors-and-windows) · [Bolero and media](#bolero-and-media) · [Parking and reversing camera](#parking-and-reversing-camera) · [Lights and wipers](#lights-and-wipers) · [DSG and chassis](#dsg-and-chassis) · [Locks and accessory equipment](#locks-and-accessory-equipment) · [Navigation and other equipment](#navigation-and-other-equipment) · [Additional equipment and retrofit checks](#additional-equipment-and-retrofit-checks) · [Additional 5E configurations](#additional-5e-configurations)

[Save and restore](#save-and-restore) · [Oil temperature](#tweak-002) · [Fan bars](#tweak-012) · [Folding mirrors](#tweak-018) · [Camera type](#tweak-047) · [XDS](#tweak-069) · [Battery](#tweak-085)

### Instruments and trip computer

- [(001) Needle sweep](#tweak-001) — Run a gauge self-test at start-up.
- [(002) Oil temperature](#tweak-002) — Add the oil temperature page to driving data.
- [(003) Refuel quantity](#tweak-003) — Estimate how much fuel will fit.
- [(004) Lap timer](#tweak-004) — Show a stopwatch in the cluster.
- [(005) Cluster welcome graphic](#tweak-005) — Select a supported startup image.
- [(006) Consumption correction](#tweak-006) — Calibrate the trip estimate against fuel receipts.
- [(007) Temperature units](#tweak-007) — Change the temperature readout.
- [(008) Instrument language](#tweak-008) — Set the language of the trip computer.
- [(009) Ice warning thresholds](#tweak-009) — Inspect or adjust when the ice indication appears and clears.
- [(010) Fixed speed reminder](#tweak-010) — Enable a 120 km/h cluster reminder.
- [(011) Battery display check](#tweak-011) — Find out whether the older SOC screen exists. *Read only.*

### Climatronic and comfort

- [(012) Fan bars in AUTO](#tweak-012) — Show automatic fan speed on the climate panel.
- [(013) Air Care memory](#tweak-013) — Retain cabin filtration after restarting.
- [(014) Climate panel LED brightness](#tweak-014) — Fine-tune an indicator dimming curve.
- [(015) Seat heating memory](#tweak-015) — Remember heating level per front seat.
- [(016) Soft switch illumination](#tweak-016) — Ramp up backlighting when switched on.
- [(017) Cabin lights with boot open](#tweak-017) — Keep the cabin dark when opening just the boot.

### Folding mirrors and windows

- [(018) One press mirror folding](#tweak-018) — Choose short or long lock press.
- [(019) Remote folding menu](#tweak-019) — Enable the power-folding option in Bolero.
- [(020) Passenger mirror dip](#tweak-020) — Aim the passenger mirror down in reverse.
- [(021) Unfold on ignition](#tweak-021) — Try delaying mirror opening until ignition.
- [(022) Entry lamps with mirrors folded](#tweak-022) — Keep door entry lights available when folded.
- [(023) Mirror heating with rear defrost](#tweak-023) — Check whether rear defrost can trigger both mirrors. *Read only.*
- [(024) Open windows by remote](#tweak-024) — Ventilate with a sustained unlock press.
- [(025) Close windows by remote](#tweak-025) — Close the windows by holding lock.
- [(026) Windows after ignition off](#tweak-026) — Keep window controls available briefly after opening a door.
- [(027) Rain closing](#tweak-027) — Allow supported sensors to request window closure.
- [(028) Keyless window comfort](#tweak-028) — Enable comfort opening and closing from KESSY.
- [(029) Sunroof comfort direction](#tweak-029) — Choose sliding instead of tilt for remote opening.

### Bolero and media

- [(030) Bolero startup logo](#tweak-030) — Select a built-in splash screen.
- [(031) Correct the MIB2 body graphic](#tweak-031) — Restore the Liftback image after a radio swap.
- [(032) Hands-free microphone gain](#tweak-032) — Adjust outgoing call level.
- [(033) Hide AM radio](#tweak-033) — Remove AM from the band selector.
- [(034) Green Score](#tweak-034) — Show the economy monitor.
- [(035) Driving school display](#tweak-035) — Show speed and turn indicator information.
- [(036) Automatic summer time](#tweak-036) — Use automatic European clock changes.
- [(037) SmartLink projection flags](#tweak-037) — Restore CarPlay and Android Auto after a licensed retrofit.
- [(038) USB data port after retrofit](#tweak-038) — Match the radio to an installed phone-capable socket.
- [(039) Hide MirrorLink](#tweak-039) — Remove an unused projection option.
- [(040) Optical drive eject lock](#tweak-040) — Restore operation of a locked eject button.
- [(041) Optical media copy](#tweak-041) — Expose supported disc import.
- [(042) MIB2 developer menu](#tweak-042) — Open the diagnostic menu for identification.

### Parking and reversing camera

- [(043) Parking activation tone](#tweak-043) — Mute the initial engagement beep.
- [(044) Parking audio attenuation](#tweak-044) — Keep radio volume steady when parking.
- [(045) Parking display cut-off](#tweak-045) — Adjust when the parking aid exits.
- [(046) Optical parking path](#tweak-046) — Show a predicted path on compatible OPS displays.
- [(047) Identify KA1 versus KA2](#tweak-047) — Avoid misconfiguring an existing rear camera. *Read only.*
- [(048) Park Assist kerb distance](#tweak-048) — Set the desired gap for automatic parking. *Other equipment.*

### Lights and wipers

- [(049) Comfort indicator count](#tweak-049) — Change a light tap from three to four or five flashes.
- [(050) Automatic Coming Home](#tweak-050) — Start courtesy lighting automatically in darkness.
- [(051) Coming Home trigger](#tweak-051) — Start the timer at the driver door.
- [(052) Courtesy light timers](#tweak-052) — Adjust Coming Home and Leaving Home independently.
- [(053) Fog lamps for courtesy lighting](#tweak-053) — Use fitted fog lamps as the welcome light.
- [(054) Rear position lights with DRL](#tweak-054) — Add rear visibility during daytime running.
- [(055) Cornering fog lamps](#tweak-055) — Illuminate the direction of a low-speed turn.
- [(056) Cornering lamps in reverse](#tweak-056) — Select bilateral lighting when reversing.
- [(057) Cornering speed window](#tweak-057) — Adjust the low-speed operating range.
- [(058) Bilateral parking lights](#tweak-058) — Change the parked light selection.
- [(059) Headlight flash with ignition off](#tweak-059) — Allow a brief stalk flash while parked.
- [(060) Wiper service menu](#tweak-060) — Add the blade replacement option to Bolero.
- [(061) Front tear wipe](#tweak-061) — Choose whether a delayed wipe follows washing.
- [(062) Wiper parking after switch-off](#tweak-062) — Finish the stroke when switching off.
- [(063) Rear wipe in reverse](#tweak-063) — Stop the rear sweep triggered by reverse.
- [(064) Headlamp washer interval](#tweak-064) — Set the wash count before a headlamp wash.
- [(065) LED number plate lamps](#tweak-065) — Match the load type after an LED plate lamp retrofit.
- [(066) Footwell light slider](#tweak-066) — Expose brightness control for installed footwell lamps.

### DSG and chassis

- [(067) Unlock when selecting Park](#tweak-067) — Request door unlocking in P.
- [(068) Hill Start Assist timing](#tweak-068) — Adjust the existing hill-start assistance response.
- [(069) XDS intervention](#tweak-069) — Adjust the electronic differential lock response.
- [(070) Steering assistance curve](#tweak-070) — Change steering effort where the rack supports it.
- [(071) Driving profile switchover](#tweak-071) — Compare steering profile transition modes.
- [(072) Brake disc drying](#tweak-072) — Inspect and select supported wet-brake compensation.
- [(073) DSG coasting configuration](#tweak-073) — Identify freewheel settings associated with driving profiles. *Read only.*
- [(074) ESC and ASR menu audit](#tweak-074) — Identify the modes the car actually offers. *Read only.*
- [(075) Haldex operating logic](#tweak-075) — Set the AWD coupling preference. *Other equipment.*
- [(076) Soundaktor volume](#tweak-076) — Reduce the artificial engine sound.
- [(077) Driving profile display](#tweak-077) — Restore the menu for installed driving modes.

### Locks and accessory equipment

- [(078) Acoustic lock confirmation](#tweak-078) — Offer audible feedback on lock or unlock.
- [(079) Horn with ignition off](#tweak-079) — Allow horn operation when parked.
- [(080) Pulsing start button](#tweak-080) — Enable the heartbeat illumination effect.
- [(081) Power tailgate from key](#tweak-081) — Allow remote closing on supported estates. *Other equipment.*
- [(082) Power tailgate from cabin](#tweak-082) — Enable closing from the interior switch. *Other equipment.*
- [(083) Door exit lamps](#tweak-083) — Enable installed courtesy or warning lights.
- [(084) Inside door handle lighting](#tweak-084) — Enable installed PR-QQ1 handle LEDs.
- [(085) Register a replacement battery](#tweak-085) — Record the installed battery in energy management.

### Navigation and other equipment

- [(086) Compass in the cluster](#tweak-086) — Show direction information supplied by navigation.
- [(087) Offroad information screen](#tweak-087) — Expose a navigation-based compass screen. *Other equipment.*
- [(088) Virtual Cockpit vRS tubes](#tweak-088) — Select the sport dial design. *Other equipment.*
- [(089) High beam assist memory](#tweak-089) — Retain an existing assist selection. *Other equipment.*
- [(090) Lane Assist preference memory](#tweak-090) — Remember the last selection on supported cameras. *Other equipment.*
- [(091) ACC switch step selection](#tweak-091) — Identify the 1 km/h stalk mode. *Read only.*

### Additional equipment and retrofit checks

- [(092) Air Care activation](#tweak-092) — Expose the filtration control on supported digital climate units.
- [(093) Driver personalisation on the facelift](#tweak-093) — Expose driver accounts on supported electronics.
- [(094) Plate lamps with tailgate open](#tweak-094) — Add light while loading the boot.
- [(095) Cluster lighting with position lamps](#tweak-095) — Alter when the dial scale illuminates.
- [(096) Rear fog reminder speed](#tweak-096) — Set an earlier rear fog reminder.
- [(097) Dual rear fog assessment](#tweak-097) — Check whether a second fog output exists. *Read only.*
- [(098) Xenon presentation mode](#tweak-098) — Show the startup movement on supported levelling systems. *Other equipment.*
- [(099) Columbus MIB1 WLAN hotspot](#tweak-099) — Expose the local wireless hotspot. *Other equipment.*
- [(100) Facelift LED eyebrow check](#tweak-100) — Identify the two DRL strip outputs. *Read only.*
- [(101) Blade service angle](#tweak-101) — Inspect the configured parking angle. *Read only.*
- [(102) Auto Hold equipment check](#tweak-102) — Identify an actual Auto Hold memory setting. *Read only.*
- [(103) Start/Stop inhibition diagnosis](#tweak-103) — Find the reason for an unavailable stop phase. *Read only.*

### Additional 5E configurations

- [(104) Memory seat easy entry](#tweak-104) — Move a compatible electric seat for access. *Other equipment.*
- [(105) Courtesy lighting with both lamp sets](#tweak-105) — Combine fog and dipped lights during approach. *Other equipment.*
- [(106) DRL dimming during indication](#tweak-106) — Lower the corresponding LED strip brightness while turning.
- [(107) DRL settings menu](#tweak-107) — Expose the daytime running lights menu.
- [(108) Ambient colour menu](#tweak-108) — Restore the colour picker on an equipped facelift.
- [(109) High beam thresholds](#tweak-109) — Read automatic headlamp activation and release speeds. *Read only.*
- [(110) High beam assist configuration](#tweak-110) — Identify facelift versus earlier hardware. *Read only.*
- [(111) Traffic sign recognition](#tweak-111) — Check the display and camera chain for Sign Assist. *Read only.*
- [(112) Lane Assist commissioning check](#tweak-112) — Identify camera and steering prerequisites. *Read only.*
- [(113) Factory towbar integration](#tweak-113) — Audit an installed trailer module. *Read only.*
- [(114) Trailer Assist prerequisites](#tweak-114) — Check if steering assistance for reversing a trailer is supported. *Read only.*

## Save and restore

1. Park securely in P with the parking brake applied. Connect the interface, switch ignition on with engine off and maintain stable voltage. Run **Auto-Scan → Auto Detect → Start → Save**. Keep the unredacted file private. Record pre-existing faults before changing anything.
2. Check the entire entry first. For each controller save the exact coding, original channel values, subsystem, units and menu settings. An Auto-Scan alone omits adaptations. In **Applications → Controller Channels Map** enter the address, select Adaptations and CSV, then Go. If a map is unavailable, record every original value manually.
3. Follow the route shown. Access numbers are tied to the cited operation. If VCDS rejects a login, shows a different label or lacks a field, stop. A controller already accepting the operation may omit the access step. Address 09 on many facelift cars uses named adaptations even when early cars used long coding. Search by the distinctive words, including German spellings.
4. **Adaptation** writes one field at a time. Select the channel, compare Stored value, choose New value, press Do It! and confirm. **Coding** uses zero-based bytes and bits. Select the correct subsystem, change only the named field, exit the helper and press Do It! Save before switching controllers. For a multi-step entry stop on the first failure and undo earlier writes in reverse order.
5. Close the controller, cycle ignition where appropriate and read back every changed value. Perform the entry’s check, then rescan. Save the outcome in the [validation record](VALIDATION.md). Avoid clearing faults to make a change appear successful.
6. **Rollback** uses the same module, access and function. Restore the recorded fields in reverse order, confirm each write, cycle ignition and repeat the check and scan. Use a whole saved coding string only on that same controller with no intervening edits. Never reset every adaptation or copy a donor coding string.

[↑ Contents](#contents)

## Procedures

### Tweak 001

**Needle sweep** · Like candidate

The [before and after comparison](VALIDATION.md#barrido-de-agujas) shows both needles sweeping at ignition. The [coding screenshots](VALIDATION.md#codificación-del-cuadro) show byte 1 changing from `A4` to `A5` in the helper. The lap timer shares the same byte.

1. Select → **17** → **Coding – 07 → Long Coding Helper**. Record the original coding before editing.
2. Set byte 1 bit 0, Gauge Test / Needle Sweep (Staging). Exit the helper, review the changed bits and press **Do It!**.

**Check.** Allow the car to sleep, then switch ignition on once and watch both needles. Some clusters skip repeated starts.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-check-des-aiguilles/) · [YouTube · staging](https://www.youtube.com/watch?v=opweN4tflPM) · [BRISKODA · early 5E](https://www.briskoda.net/forums/topic/299424-octavia-iii-vcds-adaptations-tried-and-tested/)

[↑ Topic](#instruments-and-trip-computer) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 002

**Oil temperature** · Like candidate

The [Like scan](COMPATIBILITY.md#lecturas-previas) already has byte 10 bit 1 set. Check the trip computer and Bolero driving-data checklist first. Leave the bit set if the label matches.

1. Select → **17** → **Coding – 07 → Long Coding Helper**. Record the original coding before editing.
2. Set byte 10 bit 1, Display Oil Temperature. Exit the helper, review the changed bits and press **Do It!**.

**Check.** Enable the item under CAR → Settings → Driving data if listed. Scroll with the wheel after warm-up. Dashes when cold can be normal.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-temperature-dhuile-sur-odb/)

[↑ Topic](#instruments-and-trip-computer) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 003

**Refuel quantity** · Like candidate

The [Like scan](COMPATIBILITY.md#lecturas-previas) has byte 10 bit 4 clear. Confirm the label and trip display support first.

1. Select → **17** → **Coding – 07 → Long Coding Helper**. Record the original coding before editing.
2. Set byte 10 bit 4, Volume to Be Replenished. Preserve the oil temperature flag in the same byte. Exit the helper, review the changed bits and press **Do It!**.

**Check.** Look for the refill estimate in driving data with a partly empty tank. Expect rounding or dashes near full.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-affichage-quantite-dappoint-sur-lodb/) · [VAGData](https://vagdata.de/octavia-5e/) · [BRISKODA · early 5E](https://www.briskoda.net/forums/topic/299424-octavia-iii-vcds-adaptations-tried-and-tested/)

[↑ Topic](#instruments-and-trip-computer) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 004

**Lap timer** · Like candidate

The [Like cluster](VALIDATION.md#codificación-del-cuadro) exposes this field in long coding. The [recorded trial](VALIDATION.md#cronómetro) shows the first lap starting and pausing. Use one route only.

1. Select → **17** → **Coding – 07 → Long Coding Helper**. Record byte 1 and locate bit 3, `Lap counter`.
2. Select that bit, preserve bit 0 (staging) and all other fields, exit the helper and review the change before **Do It!**.

On clusters that expose the setting in **Adaptation – 10** instead, record the original Lap counter value and select Display.

**Check.** Open the main cluster menu and start, stop and reset the timer while parked.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-chronometre-lap-timer/) · [BRISKODA · early 5E](https://www.briskoda.net/forums/topic/299424-octavia-iii-vcds-adaptations-tried-and-tested/)

[↑ Topic](#instruments-and-trip-computer) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 005

**Cluster welcome graphic** · Like candidate

Only if Display depiction is present with variant choices.

1. Select → **17** → Security Access – 16 → `20103` → Do It! → **Adaptation – 10**. Record the original values before editing.
2. Search for Display representation, Displaydarstellung or Depiction. Select variant 3 for the reported vRS graphic. Variants 1 and 2 are Škoda designs on the source cluster. Save each new value with **Do It!** and confirm.

**Check.** Lock and let the display shut down. Check its next wake-up. A missing image means this dataset lacks the artwork.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-logo-vrs-demarrage-odb/)

[↑ Topic](#instruments-and-trip-computer) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 006

**Consumption correction** · Like candidate

Use several comparable full-to-full fills and the same trip distance. Record the current correction percentage.

1. Select → **17** → **Adaptation – 10**. Record the original values before editing.
2. Compute actual L/100 km as 100 × litres added ÷ distance in km. Multiply the stored percentage by actual consumption ÷ indicated consumption.
3. Select Display correction of consumptions and operating range. For example, 100% × 6.3 ÷ 6.0 gives 105%. Enter the nearest allowed value. The source reports 85–115%. Investigate outliers before writing. Save each new value with **Do It!** and confirm.

**Check.** Compare the next full tank with its reset trip average. This changes the estimate and range only.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-correction-de-laffichage-de-consommation-de-lodb/)

[↑ Topic](#instruments-and-trip-computer) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 007

**Temperature units** · Like candidate

Check the normal units menu first.

1. Select → **17** → Security Access – 16 → `20103` → Do It! → **Adaptation – 10**. Record the original values before editing.
2. Open Units adjusted → Temperature. Choose Degrees Celsius or Degrees Fahrenheit. Save each new value with **Do It!** and confirm.

**Check.** Check outside temperature and any linked radio units.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-temperature-en-degres-celsius-ou-fahrenheit/)

[↑ Topic](#instruments-and-trip-computer) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 008

**Instrument language** · Like candidate

Photograph the menu before changing languages.

1. Select → **17** → Security Access – 16 → `20103` → Do It! → **Adaptation – 10**. Record the original values before editing.
2. Select Language version and choose a language installed in the cluster. Save each new value with **Do It!** and confirm.

**Check.** Check the cluster menus and any independent Bolero language setting.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-changer-la-langue-de-lodb/)

[↑ Topic](#instruments-and-trip-computer) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 009

**Ice warning thresholds** · Like candidate

Only paired, clearly labelled temperature channels in the same units. Keep the warning functional.

1. Select → **17** → Security Access – 16 → `20103` → Do It! → **Adaptation – 10**. Record the original values before editing.
2. Search for ice warning entry temperature and ice warning exit temperature under Outside temperature. Record both. Keep exit above entry so the warning does not oscillate. Save each new value with **Do It!** and confirm.
3. If an earlier alert is needed, raise both by one permitted step, exit first. Preserve the original gap and restore both if either write fails.

**Check.** Read both back and observe normal cold-weather operation. Road ice can occur above the indicated threshold.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-modifier-les-seuils-dalerte-en-cas-de-risque-de-verglas/)

[↑ Topic](#instruments-and-trip-computer) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 010

**Fixed speed reminder** · Like candidate

Check for a configurable winter tyre or speed warning first.

1. Select → **17** → **Coding – 07 → Long Coding Helper**. Record the original coding before editing.
2. Set byte 0 bit 6 only if labelled Speed warning at 120 kph (75 mph). Exit the helper, review the changed bits and press **Do It!**.

**Check.** Read back the flag. Check the message only during normal lawful driving.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-alerte-depassement-120-km-h/)

[↑ Topic](#instruments-and-trip-computer) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 011

**Battery display check** · Conditional · **Read only**

Read only. Owners report removal on later clusters, including around MY16.

1. Select → **17**. Leave all values as found.
2. With ignition off, hold the trip reset button and release when Battery or SOC appears. Avoid resetting the trip if you need it.
3. In Adaptation search for No-voltage display. Its presence alone does not establish support. If the screen is absent, use 19 live data in the diagnostic guide.

**Check.** Compare any displayed percentage with gateway state of charge at the same time. Neither measures remaining battery life.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-niveau-de-charge-de-la-batterie-sur-lodb/) · [BRISKODA · SOC](https://www.briskoda.net/forums/topic/423978-checking-battery-state/)

[↑ Topic](#instruments-and-trip-computer) · [Contents](#contents)

### Tweak 012

**Fan bars in AUTO** · Like candidate

Confirm Climatronic with an AUTO key and fan scale. The [before and after comparison](VALIDATION.md#climatronic) shows the fan bars staying lit when AUTO is selected.

1. Select → **08** → **Coding – 07 → Long Coding Helper**. Record the original coding before editing.
2. On the [Like Climatronic](VALIDATION.md#climatronic), use the byte 11 bits 6–7 dropdown for `Blower display in auto operation`. Select activated (`40` in the field). The helper showed the complete byte changing from `08` to `48`. Preserve the other fields. Exit the helper, review the change and press **Do It!**.

**Check.** Select AUTO and change the temperature request. The bars should change while AUTO stays selected.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-affichage-de-la-vitesse-de-ventilation-sur-la-climatisation-en-mode-auto/) · [VAGData](https://vagdata.de/octavia-5e/) · [BRISKODA · early 5E](https://www.briskoda.net/forums/topic/299424-octavia-iii-vcds-adaptations-tried-and-tested/)

[↑ Topic](#climatronic-and-comfort) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 013

**Air Care memory** · Conditional

Only panels that already offer Air Care.

1. Select → **08** → **Adaptation – 10**. Record the original values before editing.
2. Find IDE12229, Filterung Innenraumluft: speichern. Set active. Save each new value with **Do It!** and confirm.

**Check.** Enable Air Care, cycle ignition and inspect the setting again under comparable conditions.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-activer-la-fonction-memoire-aircare/)

[↑ Topic](#climatronic-and-comfort) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 014

**Climate panel LED brightness** · Experimental

Experimental. Only controllers exposing the named Y4 points as percentages.

1. Select → **08** → **Adaptation – 10**. Record the original values before editing.
2. Record Dimming_characteristic_2-Y4, Dimming_characteristic_3-Y4 and Dimming_characteristic_5-Y4. The example reads 21%, 12% and 10%.
3. Change one Y4 point by a small permitted step. Check which indicators change before considering the other two. Preserve the order of the curve. Save each new value with **Do It!** and confirm.

**Check.** Compare panel readability in daylight and darkness at the same dimmer position.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-ajustement-de-lintensite-des-led-de-la-climatisation/)

[↑ Topic](#climatronic-and-comfort) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 015

**Seat heating memory** · Conditional

Only if seat heaters and matching controls are fitted.

1. Select → **08** → **Adaptation – 10**. Record the original values before editing.
2. Choose Retention of driver’s seat heater level and set active. Repeat for Retention of passenger’s seat heater level only if wanted and supported. Save each new value with **Do It!** and confirm.

**Check.** Try a low setting for each seat, restart and verify each side separately. Some controllers offer timed retention.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-memoire-des-sieges-chauffants/) · [BRISKODA · early 5E](https://www.briskoda.net/forums/topic/299424-octavia-iii-vcds-adaptations-tried-and-tested/)

[↑ Topic](#climatronic-and-comfort) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 016

**Soft switch illumination** · Like candidate

BCM with dimmable terminal 58 lighting.

1. Select → **09** → Security Access – 16 → `31347` → Do It! → **Adaptation – 10**. Record the original values before editing.
2. Search for KL58 Einschalten mit Rampe in Interior lighting. Set active. Save each new value with **Do It!** and confirm.

**Check.** Turn the sidelights off and on in a dark garage and observe switch illumination.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-activation-de-leclairage-interieur-progressif/)

[↑ Topic](#climatronic-and-comfort) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 017

**Cabin lights with boot open** · Like candidate

Check that the luggage lamps have independent control.

1. Select → **09** → Security Access – 16 → `31347` → Do It! → **Adaptation – 10**. Record the original values before editing.
2. Set Innenlicht bei offenem Heckdeckel einschalten to not active. Save each new value with **Do It!** and confirm.

**Check.** Open only the tailgate, then a door. Confirm luggage illumination and normal door-triggered cabin lighting.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-desactivation-de-leclairage-interieur-a-louverture-du-coffre/)

[↑ Topic](#climatronic-and-comfort) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 018

**One press mirror folding** · Like candidate

The [Like BCM lists the mode channel](VALIDATION.md#retrovisores). Read its stored value first. If the menu is missing, see the next procedure.

1. Select → **09** → Security Access – 16 → `31347` → Do It! → **Adaptation – 10**. Record the original values before editing.
2. Search Spiegelverstellung or Access control 2 for Funk Spiegelanklappung Modus. Choose by lock command via remote control key for a short press. The alternative by convenience operation via remote control key uses a hold. Save each new value with **Do It!** and confirm.

**Check.** Enable folding under CAR → Mirrors if offered. Compare a short lock press and a hold, then unlock and check both mirrors.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-reglage-du-rabattement-des-retroviseurs-avec-la-telecommande/) · [AS-Coding · 5E FL](https://www.ascoding.ch/en/skoda-octavia-3-5e-facelift-e/) · [VAGData](https://vagdata.de/octavia-5e/)

[↑ Topic](#folding-mirrors-and-windows) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 019

**Remote folding menu** · Like candidate

The [Like scan and passenger door screenshot](VALIDATION.md#retrovisores) show bit 6 set in both doors at baseline. Check the BCM and menu first. Verify both mirrors fold fully with the rotary switch.

1. Select → **52** → **Coding – 07 → Long Coding Helper**. Record the original coding before editing.
2. Enable byte 4 bit 6, Comfort Mirror Folding, on 52. Exit the helper, review the changed bits and press **Do It!**. Repeat on 42 only if the same label appears.
3. Open 09 → Security Access 16 → 31347 → Adaptation 10. Activate Funk Spiegelanklappen and Menuesteuerung Funk Spiegel anklappen under mirror settings. Save each with **Do It!** and select the [press mode](#tweak-018).

**Check.** Open CAR → Settings → Mirrors, tick remote folding and try both doors. Revert all changed fields if only one side operates.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-rabattre-automatiquement-les-retroviseurs/) · [AS-Coding · 5E FL](https://www.ascoding.ch/en/skoda-octavia-3-5e-facelift-e/)

[↑ Topic](#folding-mirrors-and-windows) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 020

**Passenger mirror dip** · Experimental

**No effect on the tested Like.** [The owner reported](VALIDATION.md#retrovisores) that the passenger mirror did not dip in reverse. The final settings in 52 and 09 are unknown. For a separate trial, first mark the normal view.

1. Select → **52** → **Coding – 07 → Long Coding Helper**. Record the original coding before editing.
2. Set byte 4 bits 2 and 3 only if labelled Reverse Gear Mirror Dipping and Position Memory for Reverse Gear Mirror Dipping. Exit the helper, review the changed bits and press **Do It!**.
3. Open 09 → Security Access 16 → 31347 → Adaptation 10. Enable Spiegelabsenkung bei Rueckwaertsfahrt and Menuesteuerung Spiegelabsenkung. Save each with **Do It!**, then activate lowering in CAR → Mirrors.
4. With the car secured, foot brake applied and mirror knob on the passenger side (R on a left-hand-drive car), select reverse and set the desired view. Leave reverse and return the knob to neutral.

**Check.** Repeat several times and check accurate return to the original view. Restore the saved fields if it drifts.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-abaisser-le-retroviseur-passager-lors-de-la-marche-arriere/) · [AS-Coding · 5E FL](https://www.ascoding.ch/en/skoda-octavia-3-5e-facelift-e/) · [Octavia Club Polska](https://forum.octaviaclub.pl/forum/octavia-iii-5e/doposa%25C5%25BCanie-retrofitting/2607610-vcds-sprawdzone-kodowania) · [BRISKODA · MY17 Scout](https://www.briskoda.net/forums/topic/438635-my17-vcds-adaptations/) · [YouTube · mirror dip](https://www.youtube.com/watch?v=8xsCW6CxCbc)

[↑ Topic](#folding-mirrors-and-windows) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 021

**Unfold on ignition** · Experimental

Experimental. Timing varies with the door firmware. Record what happens on unlock, door opening and ignition first.

1. Select → **09** → Security Access – 16 → `31347` → Do It! → **Adaptation – 10**. Record the original values before editing.
2. In Spiegelverstellung find Signalisierung_Spiegelanklappung. Set not active only if the channel exists and folding already works. Save each new value with **Do It!** and confirm.

**Check.** Repeat the three events and check for unintended loss of folding confirmation. Revert if timing stays the same.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-rabattre-les-retroviseurs-avec-le-contact/) · [BRISKODA · door variants](https://www.briskoda.net/forums/topic/450850-ovtavia-3-fl-mirror-coding/)

[↑ Topic](#folding-mirrors-and-windows) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 022

**Entry lamps with mirrors folded** · Conditional

Requires actual lamps and labelled outputs on both front doors.

1. Select → **52** → **Coding – 07 → Long Coding Helper**. Record the original coding before editing.
2. Clear byte 1 bit 5, Door Entry Lights inactive while Mirrors folded. Exit the helper, review the changed bits and press **Do It!**. Repeat on 42 only if the same flag is present.

**Check.** Compare both lamps with the mirrors open and folded in darkness.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-conserver-leclairage-exterieur-avec-les-retroviseurs-rabattus/)

[↑ Topic](#folding-mirrors-and-windows) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 023

**Mirror heating with rear defrost** · Experimental · **Read only**

Read only. The source clears a flag labelled active, creating a polarity ambiguity.

1. Select → **52**. Leave all values as found.
2. Open Coding 07 → Long Coding Helper on 52 and 42. Record byte 9 bit 2 and its full Rear window heater trigger description. Exit without saving.
3. Compare heater requests in both door modules with the knob neutral, first with rear defrost off and then on. Stop if the field is missing or ambiguous.

**Check.** Check whether both glasses clear under the same conditions. Confirm the meaning in the exact door dataset before any change.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-activer-le-degivrage-automatique-des-retroviseurs-avec-la-lunette-arriere/)

[↑ Topic](#folding-mirrors-and-windows) · [Contents](#contents)

### Tweak 024

**Open windows by remote** · Like candidate

Requires working one-touch windows. Check CAR → Opening and closing first.

1. Select → **09** → Security Access – 16 → `31347` → Do It! → **Adaptation – 10**. Record the original values before editing.
2. Find Komfortoeffnen under Zugangskontrolle 2 or ZV Komfort. Set active and confirm with **Do It!**. Select all windows or driver only in the car menu if offered.

**Check.** Hold unlock with the car in sight and release midway. Confirm travel stops.

[AS-Coding · 5E FL](https://www.ascoding.ch/en/skoda-octavia-3-5e-facelift-e/)

[↑ Topic](#folding-mirrors-and-windows) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 025

**Close windows by remote** · Like candidate

Requires functioning anti-pinch and learned end stops.

1. Select → **09** → Security Access – 16 → `31347` → Do It! → **Adaptation – 10**. Record the original values before editing.
2. Find Komfortschliessen under Zugangskontrolle 2 or ZV Komfort. Set active. Save each new value with **Do It!** and confirm.

**Check.** With all openings clear, hold lock and release midway. Check each window before leaving.

[AS-Coding · 5E FL](https://www.ascoding.ch/en/skoda-octavia-3-5e-facelift-e/)

[↑ Topic](#folding-mirrors-and-windows) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 026

**Windows after ignition off** · Like candidate

For a BCM with both retained-power fields.

1. Select → **09** → Security Access – 16 → `31347` → Do It! → **Adaptation – 10**. Record the original values before editing.
2. Set Freigabenachlauf FH bei Kl 15 aus to active. Then set Freigabenachlauf FH bei Tueroeffnen abbrechen to not active. Save each new value with **Do It!** and confirm.

**Check.** Switch off, open the driver door and test the window. Verify operation ends when the car locks.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-activer-le-fonctionnement-des-vitres-contact-coupe/)

[↑ Topic](#folding-mirrors-and-windows) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 027

**Rain closing** · Experimental

Skip this procedure on the [scanned Like](COMPATIBILITY.md#centralitas). It has RLHS, while this route requires a compatible RLFS subsystem. Older RLHS reports conflict.

1. Select → **09** → Security Access – 16 → `31347` → Do It! → **Adaptation – 10**. Record the original values before editing.
2. Under ZV Komfort or Access Control set Regenschliessen_ein_aus to active, Regenschliessen_art to Permanent and Menuesteuerung Regenschliessen to active. Save each new value with **Do It!** and confirm.
3. Save, then open 09 → Coding 07 and select the RLFS subsystem. If byte 0 explicitly lists Rain Light Function and Rain Closing, enable bits 1 and 2 respectively. Never apply these to the parent BCM.
4. Enable rain closing in CAR, set wipers to Auto, leave a small gap and lock the empty car.

**Check.** Wet the sensor area with clean water while watching the car. If it fails, restore all fields. Do not rely on an untested rain-close menu.

[VAG-Coding 27](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-facelift-fermeture-automatique-des-vitres-en-cas-de-pluie/) · [VAG-Coding 146](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-fermeture-automatique-des-vitres-en-cas-de-pluie/) · [BRISKODA · early 5E](https://www.briskoda.net/forums/topic/299424-octavia-iii-vcds-adaptations-tried-and-tested/) · [AS-Coding · 5E FL](https://www.ascoding.ch/en/skoda-octavia-3-5e-facelift-e/)

[↑ Topic](#folding-mirrors-and-windows) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 028

**Keyless window comfort** · Conditional

Requires keyless door handles, beyond a start button.

1. Select → **09** → Security Access – 16 → `31347` → Do It! → **Adaptation – 10**. Record the original values before editing.
2. Set Kessy Komfort oeffnen and Kessy Komfort schliessen to active under Access control. Save each new value with **Do It!** and confirm.

**Check.** With the key outside, hold the appropriate handle surface and release before full travel.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-ouverture-fermeture-vitres-avec-kessy/)

[↑ Topic](#folding-mirrors-and-windows) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 029

**Sunroof comfort direction** · Conditional

The [Like scan](COMPATIBILITY.md#centralitas) identifies a J245 sunroof controller under 09. Confirm roof initialisation and the named channel.

1. Select → **09** → Security Access – 16 → `31347` → Do It! → **Adaptation – 10**. Record the original values before editing.
2. Set SAD Richtung Komfortoeffnen to Open. Save each new value with **Do It!** and confirm.

**Check.** Hold unlock briefly in view of the roof and check slide direction. Verify normal closure.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-ouverture-complete-du-toit-ouvrant-avec-la-telecommande/)

[↑ Topic](#folding-mirrors-and-windows) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 030

**Bolero startup logo** · Like candidate

MIB2 with a labelled brand design field. First record the software train in System information.

1. Select → **5F** → Security Access – 16 → `20103` → Do It! → **Coding – 07 → Long Coding Helper**. Record the original coding before editing.
2. In byte 18 edit only the logo field, bits 0–2. The source maps the low three bits to 0 Škoda, 1 vRS, 2 Scout, 3 L&K, 4 GreenLine and 7 Monte Carlo. Use only a variant identified by the helper. Preserve bits 3–7. Exit the helper, review the changed bits and press **Do It!**.

**Check.** Restart 5F by holding the power knob until it reboots. Check a full cold start as well. If the image is unchanged, restore the original field.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-modifier-le-logo-de-demarrage-de-lecran/)

[↑ Topic](#bolero-and-media) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 031

**Correct the MIB2 body graphic** · Like candidate

Use only to correct the wrong vehicle variant on compatible MIB2. Affects parking, vehicle and climate graphics.

1. Select → **5F** → Security Access – 16 → `20103` → Do It! → **Coding – 07 → Long Coding Helper**. Record the original coding before editing.
2. Record bytes 0–2 in hex. The reference for the facelift Liftback is 03 73 11 and facelift Combi is 03 73 12. Earlier Liftback and Combi are 03 73 01 and 03 73 02. Historical vRS examples end 51 or 52 and Scout ends 42. Exit the helper, review the changed bits and press **Do It!**.
3. If the helper identifies the same fields, select the actual model, generation and body. Preserve all remaining bytes. Leave a correct graphic alone.

**Check.** Reboot. Compare the vehicle silhouette, rear camera, parking overlay, climate and audio layout with the original screenshots.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-modifier-limage-du-vehicule-du-mib2/)

[↑ Topic](#bolero-and-media) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 032

**Hands-free microphone gain** · Like candidate

Use an existing Bluetooth hands-free connection.

1. Select → **5F** → Security Access – 16 → `20103` → Do It! → **Adaptation – 10**. Record the original values before editing.
2. Search for Microphone sensitivity or Mikrofonempfindlichkeit. Record the dB setting and change by one available step. The example starts at 0 dB. Save each new value with **Do It!** and confirm.

**Check.** Make a call while parked and ask the listener about level, clipping and echo. Revert if worse.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-ajustement-de-la-sensibilite-du-microphone/)

[↑ Topic](#bolero-and-media) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 033

**Hide AM radio** · Like candidate

Requires a tuner with the AM_disable field.

1. Select → **5F** → **Coding – 07 → Long Coding Helper**. Record the original coding before editing.
2. Set byte 14 bit 1, AM_disable. Clear the same bit to restore AM if originally clear. Exit the helper, review the changed bits and press **Do It!**.

**Check.** Reboot the radio. Check the band list, FM presets and DAB if fitted.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-desactiver-la-frequence-am/) · [BRISKODA · early 5E](https://www.briskoda.net/forums/topic/299424-octavia-iii-vcds-adaptations-tried-and-tested/)

[↑ Topic](#bolero-and-media) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 034

**Green Score** · Like candidate

MIB2 with the ECO application and vehicle data support.

1. Select → **5F** → Security Access – 16 → `20103` → Do It! → **Adaptation – 10**. Record the original values before editing.
2. In Car_Function_Adaptations_Gen2 enable menu_display_user_eco_rating and then menu_display_user_eco_rating_over_threshold_high. Save each new value with **Do It!** and confirm.

**Check.** Restart 5F. Open CAR → Selection and look for the eco monitor. If it stays blank or unavailable after a trip, revert both.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-activer-le-mode-green-score-monitor/)

[↑ Topic](#bolero-and-media) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 035

**Driving school display** · Like candidate

Requires the driving school function in 5F.

1. Select → **5F** → Security Access – 16 → `20103` → Do It! → **Adaptation – 10**. Record the original values before editing.
2. Activate Driving_school in Vehicle function list CAN. In Vehicle menu operation enable menu_display_driving_school and menu_display_driving_school_over_threshold_high. Save each new value with **Do It!** and confirm.

**Check.** Reboot and select Driving school in CAR. Test the stationary indicators. Restore all three values if unavailable.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-activer-mode-auto-ecole/)

[↑ Topic](#bolero-and-media) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 036

**Automatic summer time** · Conditional

Check the date/time menu first. The BRISKODA example concerns navigation units. Bolero support varies.

1. Select → **5F** → Security Access – 16 → `20103` → Do It! → **Adaptation – 10**. Record the original values before editing.
2. Select Summertime → automatic and choose Europe if offered. Save each new value with **Do It!** and confirm.

**Check.** Check local time, time zone and automatic summer time after a restart.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-activation-du-changement-automatique-de-lheure-ete-hiver/) · [BRISKODA · early 5E](https://www.briskoda.net/forums/topic/299424-octavia-iii-vcds-adaptations-tried-and-tested/)

[↑ Topic](#bolero-and-media) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 037

**SmartLink projection flags** · Retrofit

Requires valid SmartLink activation, compatible firmware and data USB. Stop at an activation-key prompt.

1. Select → **5F** → Security Access – 16 → `20103` → Do It! → **Adaptation – 10**. Record the original values before editing.
2. Under Vehicle configuration enable Apple_DIO for CarPlay and Google_GAL for Android Auto, only for installed features. Save each new value with **Do It!** and confirm.

**Check.** Reboot. With a known data cable and unlocked phone, confirm the platform appears, launches and plays audio.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-ajouter-carplay-android-auto-apres-activation-smartlink-mib2-2xxt/)

[↑ Topic](#bolero-and-media) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 038

**USB data port after retrofit** · Retrofit

Requires the correct physical socket and cable. Compare the existing USB port count first.

1. Select → **5F** → **Coding – 07 → Long Coding Helper**. Record the original coding before editing.
2. In byte 19 inspect the USB field covering bits 6–7. Use the named USB and iPhone or usb_iPod option for the matching port. Some examples show C0 as the field mask. Preserve the camera flag and all lower bits. Exit the helper, review the changed bits and press **Do It!**.
3. If the port is disabled, open 5F → Security Access 16 → 20103 → Adaptation 10. Activate Interface for external media activation → connection 1 for the fitted port.

**Check.** Restart 5F. Check USB audio, licensed projection, charging and reversing camera.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-activer-le-port-usb-pour-iphone-carplay-retrofit/) · [Wirer · USB](https://wirer.sk/o3_usb-hub/2/)

[↑ Topic](#bolero-and-media) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 039

**Hide MirrorLink** · Conditional

Applicable only if MirrorLink is already present.

1. Select → **5F** → Security Access – 16 → `20103` → Do It! → **Adaptation – 10**. Record the original values before editing.
2. Set Vehicle configuration → Mirror_link to disabled. Leave Apple_DIO and Google_GAL as found. Save each new value with **Do It!** and confirm.

**Check.** Restart 5F. Check that the other SmartLink options still work.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-desactiver-mirrorlink/)

[↑ Topic](#bolero-and-media) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 040

**Optical drive eject lock** · Conditional

Requires a physical optical drive.

1. Select → **5F** → **Adaptation – 10**. Record the original values before editing.
2. Find Auswurfssperre or CD Eject Button. In the eject-lock field choose inactive to allow ejection or active to lock it. Confirm the label indicates a lock. Save each new value with **Do It!** and confirm.

**Check.** Check eject with a dispensable disc only after restoring normal operation.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-verrouiller-le-bouton-dejection-du-cd-dvd/)

[↑ Topic](#bolero-and-media) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 041

**Optical media copy** · Conditional

For an optical drive with local media storage, typically Columbus.

1. Select → **5F** → Security Access – 16 → `20103` → Do It! → **Adaptation – 10**. Record the original values before editing.
2. Set Copy multimedia data → Optical drive to On when offered. Save each new value with **Do It!** and confirm.

**Check.** Open Media with a supported disc and look for import to local storage.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-activer-lextraction-de-cd-dvd/)

[↑ Topic](#bolero-and-media) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 042

**MIB2 developer menu** · Conditional

Only for a compatible MIB2 with Developer mode. The prefix S is part of the documented service access.

1. Select → **5F** → Security Access – 16 → `S12345` → Do It! → **Adaptation – 10**. Record the original values before editing.
2. Set Developer mode to activated. If VCDS offers a development session, follow its prompt. Stop on rejection. Save each new value with **Do It!** and confirm.
3. Restart the radio, then hold MENU until the test menu opens. Limit inspection to version and identification screens.

**Check.** Exit and restore Developer mode to its saved state. Do not start updates, erase storage or change boot options.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-activer-le-menu-cache/)

[↑ Topic](#bolero-and-media) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 043

**Parking activation tone** · Like candidate

Requires a parking controller at 10. This setting concerns the entry chime.

1. Select → **10** → Security Access – 16 → `71679` → Do It! → **Adaptation – 10**. Record the original values before editing.
2. Select Park assist activation tone or Aktivierungston für Einparkhilfe and choose Off. Save each new value with **Do It!** and confirm.

**Check.** With the car secured, engage reverse and confirm the startup tone is gone. Confirm obstacle warnings still work using a stationary target.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-desactivation-du-bip-denclenchement-de-laide-au-stationnement/)

[↑ Topic](#parking-and-reversing-camera) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 044

**Parking audio attenuation** · Like candidate

First check volume reduction in the normal Bolero parking settings.

1. Select → **10** → Security Access – 16 → `71679` → Do It! → **Adaptation – 10**. Record the original values before editing.
2. Choose Audio attenuation request or Anforderung Audioabsenkung and set Off. Save each new value with **Do It!** and confirm.

**Check.** Engage reverse at low audio volume while stationary. Confirm PDC alerts remain clearly audible.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-desactiver-la-reduction-audio-de-laide-au-stationnement/)

[↑ Topic](#parking-and-reversing-camera) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 045

**Parking display cut-off** · Like candidate

Controller-dependent. The camera may have its own timing.

1. Select → **10** → Security Access – 16 → `71679` → Do It! → **Adaptation – 10**. Record the original values before editing.
2. Find Switch-off speed for parking assist. Select a supported threshold in the reported 0–15 km/h range. Prefer a small change from the recorded setting. Save each new value with **Do It!** and confirm.

**Check.** On a clear private area have a passenger note the speed where OPS disappears after leaving reverse. Record camera behaviour separately.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-vitesse-de-desactivation-des-radars-ou-camera-de-recul/)

[↑ Topic](#parking-and-reversing-camera) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 046

**Optical parking path** · Like candidate

Requires Vehicle Path Display support in the parking module. A rear-only system may lack it.

1. Select → **10** → Security Access – 16 → `71679` → Do It! → **Coding – 07 → Long Coding Helper**. Record the original coding before editing.
2. Check byte 1 bit 5, Vehicle Path Display active. Enable it only if explicitly labelled. Exit the helper, review the changed bits and press **Do It!**.

**Check.** With brake held and parking aid active, turn the wheel slightly. Check the OPS drawing separately from lines embedded in the video.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-activer-les-lignes-de-guidage-du-park-assist/)

[↑ Topic](#parking-and-reversing-camera) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 047

**Identify KA1 versus KA2** · Like candidate · **Read only**

The [Like scan](COMPATIBILITY.md#centralitas) identifies a dedicated 6C RVC Compact and a four-channel PDC at 10. Preserve the existing setup. The PR code still needs independent confirmation.

1. Select → **5F**. Leave all values as found.
2. Check the gateway installation list and scan for 6C. Inspect 5F byte 19 bit 4 for Rear View Camera Low, and 10 byte 2 bits 4–5 for Camera type.
3. For a low camera, the documented installation uses the Low flag and the named RVC type if present. For a high camera check 6C, VPS_0x0B and its msg_bus in 5F. Wirer reports Infotainment data bus and VAG-Coding reports Comfort data bus. Preserve the working route.
4. Read 6C faults and calibration status when fitted. A replacement high camera may require parameterisation and calibration with a target. Stop on missing dataset or basic setting.

**Check.** Record whether the lines move with steering and whether the sensor overlay returns correctly. Never copy another vehicle’s complete 6C coding.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-activer-camera-de-recul-retrofit/) · [Wirer · KA2](https://wirer.sk/o3_kamera-cuvacia-ka2/3/)

[↑ Topic](#parking-and-reversing-camera) · [Contents](#contents)

### Tweak 048

**Park Assist kerb distance** · Other equipment

Only for self-parking PLA with the necessary sensors. Rear PDC alone cannot steer.

1. Select → **10** → Security Access – 16 → `71679` → Do It! → **Adaptation – 10**. Record the original values before editing.
2. Find Distance to curb or Abstand zum Bordstein. Read the unit in cm. The example uses 15 cm. Choose a supported distance while retaining clearance. Save each new value with **Do It!** and confirm.

**Check.** Check readback and supervise an ordinary assisted manoeuvre with ample space.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-augmenter-la-distance-entre-le-trottoir-et-la-voiture-park-assist/)

[↑ Topic](#parking-and-reversing-camera) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 049

**Comfort indicator count** · Like candidate

Requires comfort indicators enabled in the car menu.

1. Select → **09** → Security Access – 16 → `31347` → Do It! → **Adaptation – 10**. Record the original values before editing.
2. Find Komfortblinken Blinkzyklen under Aussenlicht_Blinker or Turn signal control. Choose 4 or 5 if listed. Restore the recorded count for stock behaviour. Save each new value with **Do It!** and confirm.
3. If the value saves but the count is unchanged, photograph current light preferences and reset only Lighting in CAR → Settings → Factory settings. Reapply your preferences.

**Check.** Tap the stalk once each way and count flashes. Retain the old count if the controller rejects the request.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-clignotant-confort/) · [AS-Coding · 5E FL](https://www.ascoding.ch/en/skoda-octavia-3-5e-facelift-e/) · [Octavia Club Polska](https://forum.octaviaclub.pl/forum/octavia-iii-5e/doposa%25C5%25BCanie-retrofitting/2607610-vcds-sprawdzone-kodowania) · [BRISKODA · early 5E](https://www.briskoda.net/forums/topic/299424-octavia-iii-vcds-adaptations-tried-and-tested/)

[↑ Topic](#lights-and-wipers) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 050

**Automatic Coming Home** · Like candidate

Use AUTO and a working light sensor. For a car without the sensor choose manual and use a main-beam flash after ignition off.

1. Select → **09** → Security Access – 16 → `31347` → Do It! → **Adaptation – 10**. Record the original values before editing.
2. Select Coming Home Verbaustatus under Comfort illumination or Aussenlicht_uebergreifend. Choose automatic, or manual for stalk activation. Set a nonzero duration in CAR. Save each new value with **Do It!** and confirm.

**Check.** In darkness switch off and open the driver door. Verify lights time out and stay off in daylight in automatic mode.

[VAG-Coding 99](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-coming-home-automatique/) · [VAG-Coding 43](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-coming-leaving-home-sans-capteur-de-lumiere/)

[↑ Topic](#lights-and-wipers) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 051

**Coming Home trigger** · Like candidate

Requires Coming Home enabled.

1. Select → **09** → Security Access – 16 → `31347` → Do It! → **Adaptation – 10**. Record the original values before editing.
2. Find Coming Home Einschaltereignis. Select Driver door instead of the ignition event if available. Save each new value with **Do It!** and confirm.

**Check.** In darkness turn off the ignition, wait, then open the driver door and observe when the timer starts.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-coming-home-a-louverture-de-la-porte-conducteur/)

[↑ Topic](#lights-and-wipers) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 052

**Courtesy light timers** · Like candidate

Record both values in seconds and the CAR menu settings.

1. Select → **09** → Security Access – 16 → `31347` → Do It! → **Adaptation – 10**. Record the original values before editing.
2. Select Menueeinstellung Cominghome and set a supported time such as 20 s. Save. Select Menueeinstellung Leaving-home Zeit per BAP and set the unlock time separately. The source reports up to 90 s. Save each new value with **Do It!** and confirm.

**Check.** Lock and unlock in darkness. Time each event separately and confirm the lamps extinguish.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-augmenter-la-duree-du-coming-leaving-home-dans-le-menu/)

[↑ Topic](#lights-and-wipers) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 053

**Fog lamps for courtesy lighting** · Conditional

Requires functional front fog lamps and existing Coming or Leaving Home.

1. Select → **09** → Security Access – 16 → `31347` → Do It! → **Adaptation – 10**. Record the original values before editing.
2. Select Coming Home Leuchten and choose Fog light or Nebellicht. The alternative Low beam uses dipped headlights. Save each new value with **Do It!** and confirm.

**Check.** Check both lock and unlock lighting in darkness, then verify ordinary dipped beams and front fog operation.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-coming-leaving-home-avec-antibrouillard/) · [BRISKODA · early 5E](https://www.briskoda.net/forums/topic/299424-octavia-iii-vcds-adaptations-tried-and-tested/)

[↑ Topic](#lights-and-wipers) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 054

**Rear position lights with DRL** · Like candidate

Check the current rear LED behaviour and local light requirements. This variant can also illuminate the cluster and other position lamps.

1. Select → **09** → Security Access – 16 → `31347` → Do It! → **Adaptation – 10**. Record the original values before editing.
2. Search for Dauerfahrlicht aktiviert zusaetzlich Standlicht under Daytime running lights. Select active. Keep individual rear lamp assignments intact. Save each new value with **Do It!** and confirm.

**Check.** Check both tails in daylight and in AUTO darkness. Confirm brake, indicator and normal lighting contrast. A lit cluster can mask the need for dipped beams.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-feux-arriere-actives-avec-les-feux-de-jour-drl/) · [BRISKODA · early 5E](https://www.briskoda.net/forums/topic/299424-octavia-iii-vcds-adaptations-tried-and-tested/)

[↑ Topic](#lights-and-wipers) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 055

**Cornering fog lamps** · Conditional

**No effect on the tested Like.** The owner reported that the fog lamps did not provide cornering light. [The two readings](VALIDATION.md#luces-de-giro) show B 12 inactive and B 13 already assigned to right cornering. Check both complete output groups together. The following procedure requires matching fog outputs and two unused B slots.

1. Select → **09** → Security Access – 16 → `31347` → Do It! → **Adaptation – 10**. Record the original values before editing.
2. Set Lichtfunktion B 12 to Abbiegelicht links on the left and Lichtfunktion B 13 to Abbiegelicht rechts on the right. Save individually. Save each new value with **Do It!** and confirm.
3. Some older vRS examples also use Leuchte8FL LB39 and Leuchte9FL RB2. Only when confirmed as supplementary cornering outputs with free B slots, assign left to B8 and right to B9. Keep main beam outputs intact.

**Check.** Check left and right with dipped beams in a clear area at walking speed, then test normal fog and main beams.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-activation-des-feux-en-virage-corner-lights/) · [VAGData](https://vagdata.de/octavia-5e/) · [BRISKODA · early 5E](https://www.briskoda.net/forums/topic/299424-octavia-iii-vcds-adaptations-tried-and-tested/)

[↑ Topic](#lights-and-wipers) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 056

**Cornering lamps in reverse** · Conditional

Requires installed and working static cornering lamps.

1. Select → **09** → Security Access – 16 → `31347` → Do It! → **Adaptation – 10**. Record the original values before editing.
2. Find statisches Kurvenlicht or Static AFS light → bei Rueckwaertsfahrt. Select both sides for illumination or Off to cancel it. Save each new value with **Do It!** and confirm.

**Check.** With the vehicle secured and dipped beams on, select reverse and then Park. Confirm both lamps follow the selection.

[VAG-Coding 104](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-allumer-les-corner-lights-en-marche-arriere/) · [VAG-Coding 23](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-desactivation-des-corner-lights-en-marche-arriere/)

[↑ Topic](#lights-and-wipers) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 057

**Cornering speed window** · Conditional

Only if static cornering is already functional and the thresholds have km/h units.

1. Select → **09** → Security Access – 16 → `31347` → Do It! → **Adaptation – 10**. Record the original values before editing.
2. In statisches Kurvenlicht record Untere Geschwindigkeitsschwelle and Obere Geschwindigkeitsschwelle. Older examples use 0 and 32 km/h.
3. To suppress stationary activation set the lower threshold to a small positive permitted value. Keep it below the upper threshold. Retain the approved upper limit. Save each new value with **Do It!** and confirm.

**Check.** Read both back and compare at rest and walking speed in a clear area.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-reglages-des-seuils-de-vitesse-pour-lactivation-des-feux-de-virage/) · [VAGData](https://vagdata.de/octavia-5e/)

[↑ Topic](#lights-and-wipers) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 058

**Bilateral parking lights** · Conditional

Check the function of the stalk with ignition off first.

1. Select → **09** → Security Access – 16 → `31347` → Do It! → **Adaptation – 10**. Record the original values before editing.
2. In Aussenlicht_uebergreifend select Parklicht ueber LSS aktiviert. Choose bilateral if listed. Save each new value with **Do It!** and confirm.

**Check.** With ignition off, operate the stalk and inspect both sides. Return it to centre and check that all parking lights turn off.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-activer-les-feux-de-stationnement-des-deux-cotes/)

[↑ Topic](#lights-and-wipers) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 059

**Headlight flash with ignition off** · Conditional

Only if the named lighting function is supported.

1. Select → **09** → Security Access – 16 → `31347` → Do It! → **Adaptation – 10**. Record the original values before editing.
2. Set Lichthupe bei Zuendung aus moeglich to active under Driving light and parking light. Save each new value with **Do It!** and confirm.

**Check.** Point at a wall, switch off and pull the stalk briefly. Confirm release extinguishes the lamps.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-appel-de-phares-sans-contact/)

[↑ Topic](#lights-and-wipers) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 060

**Wiper service menu** · Like candidate

Keep the bonnet closed and blades flat on wet glass.

1. Select → **09** → Security Access – 16 → `31347` → Do It! → **Adaptation – 10**. Record the original values before editing.
2. Find Frontscheibenwischer → Menuesteuerung Frontwischer. Set active. Save each new value with **Do It!** and confirm.

**Check.** Open CAR → Settings → Mirrors and wipers. Select service position and verify return with arms down.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-activer-le-menu-position-remplacement-des-essuie-glaces-sur-lecran/)

[↑ Topic](#lights-and-wipers) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 061

**Front tear wipe** · Like candidate

Use the labelled front comfort wipe adaptation when available.

1. Select → **09** → Security Access – 16 → `31347` → Do It! → **Adaptation – 10**. Record the original values before editing.
2. Find Scheibenwischer → Komfortwischen Front. Set active for an extra pass or not active to remove it. Save each new value with **Do It!** and confirm.
3. On earlier hardware the alternative is 09 → Coding 07 → WWS subsystem. Only if both labels match, enable byte 0 bit 3 adaptive post wiping and byte 2 bit 5 post wiping. Use one method only.

**Check.** Spray the windscreen and wait after the normal wipe sequence. Check for the extra delayed pass.

[AS-Coding · 5E FL](https://www.ascoding.ch/en/skoda-octavia-3-5e-facelift-e/) · [VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-tear-wiping/)

[↑ Topic](#lights-and-wipers) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 062

**Wiper parking after switch-off** · Like candidate

Use the BCM field where available. Earlier examples refer to a separate WWS subsystem.

1. Select → **09** → Security Access – 16 → `31347` → Do It! → **Adaptation – 10**. Record the original values before editing.
2. Select Wischer stop bei KL15 aus. Choose not active to finish parking or active for an immediate stop. On 2013–14 WWS only, the source alternatively clears byte 1 bit 4 for parking if the label agrees. Save each new value with **Do It!** and confirm.

**Check.** On wet glass, switch ignition off during a slow wipe. Confirm the selected behaviour and normal restart.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-activer-desactiver-larret-les-essuie-glaces-au-retrait-de-la-cle/) · [BRISKODA · part 2](https://www.briskoda.net/forums/topic/299424-octavia-iii-vcds-adaptations-tried-and-tested/page/2/)

[↑ Topic](#lights-and-wipers) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 063

**Rear wipe in reverse** · Conditional

Only for a fitted rear wiper. Check the Liftback tailgate first.

1. Select → **09** → Security Access – 16 → `31347` → Do It! → **Adaptation – 10**. Record the original values before editing.
2. Set Heckwischen bei Rückwärtsgang under Scheibenwischer to not active. Save each new value with **Do It!** and confirm.

**Check.** With wet glass and front wipers operating, engage reverse while secured. Verify that manual rear wiping still works.

[AS-Coding · 5E FL](https://www.ascoding.ch/en/skoda-octavia-3-5e-facelift-e/)

[↑ Topic](#lights-and-wipers) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 064

**Headlamp washer interval** · Conditional

Requires factory headlamp washers and matching SRA channels.

1. Select → **09** → Security Access – 16 → `31347` → Do It! → **Adaptation – 10**. Record the original values before editing.
2. Choose Anzahl Betaetigungen Frontwaschanlage pro SRA Aktivierung. Record the count and choose another supported count. The example uses five. Keep SRA wash time and delay at their original values. Save each new value with **Do It!** and confirm.

**Check.** With dipped beams on, observe normal wash cycles from outside the spray area. Confirm both jets work.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-reglages-des-laves-phares-xenon/)

[↑ Topic](#lights-and-wipers) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 065

**LED number plate lamps** · Retrofit

Only for compatible installed LED modules on Leuchte25KZL HA59. This circuit is unrelated to front H7 bulbs.

1. Select → **09** → Security Access – 16 → `31347` → Do It! → **Adaptation – 10**. Record the original values before editing.
2. With the output confirmed, record Lasttyp 25 and Dimmwert AB 25. Select 43 – allgemeine LED if the controller labels it that way. The paired source configuration uses AB 25 = 127 on its 0–127 scale. Save each new value with **Do It!** and confirm.

**Check.** Check both lamps with the engine off and running, then rescan 09. If the scale or load differs, restore both fields.

[VAG-Coding 91](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-supprimer-erreur-ampoule-led-de-plaque-dimmatriculation/) · [VAGData](https://vagdata.de/octavia-5e/) · [VAG-Coding 1](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-modifier-lintensite-des-led-de-plaque-dimmatriculation/)

[↑ Topic](#lights-and-wipers) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 066

**Footwell light slider** · Conditional

Requires working lamps and a supported interior lighting output.

1. Select → **09** → Security Access – 16 → `31347` → Do It! → **Adaptation – 10**. Record the original values before editing.
2. Find Interior light → light configuration → Fussraumbeleuchtung and choose installed. Keep the existing lamp type and output coding. Early BRISKODA reports include errors from unrelated ambient flags. Save each new value with **Do It!** and confirm.

**Check.** Open CAR → Lights, change the footwell percentage in darkness and confirm the lamps respond. Restore if the menu does nothing.

[BRISKODA · part 2](https://www.briskoda.net/forums/topic/299424-octavia-iii-vcds-adaptations-tried-and-tested/page/2/)

[↑ Topic](#lights-and-wipers) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 067

**Unlock when selecting Park** · Experimental

Experimental market-specific Autounlock NAR behaviour. Check automatic locking preferences and door security before testing.

1. Select → **09** → Security Access – 16 → `31347` → Do It! → **Adaptation – 10**. Record the original values before editing.
2. Search Access control or ZV for Autounlock NAR. Set active only if offered. Leave auto-lock and deadlock configuration unchanged. Save each new value with **Do It!** and confirm.

**Check.** With a spare key outside, lock normally from inside and select P after a normal drive. Check which doors unlock. Restore if the result differs from the intended behaviour.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-deverrouillage-automatique-des-portes-avec-dsg-sur-p/)

[↑ Topic](#dsg-and-chassis) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 068

**Hill Start Assist timing** · Like candidate

Requires working HSA and a fault-free ABS. Record the original enumerated choice.

1. Select → **03** → **Adaptation – 10**. Record the original values before editing.
2. Find Hill-start assistant or Berganfahrassistent. Choose Early, Normal or Late from the list. Avoid adjacent gradient threshold fields. The article specifies no universal login. Save each new value with **Do It!** and confirm.

**Check.** Read back the choice. Check normal take-off on a gentle, clear slope with the brake ready. Restore if release feels inconsistent.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-assistant-de-demarrage-en-cote-hill-start-assist/) · [VAGData](https://vagdata.de/octavia-5e/)

[↑ Topic](#dsg-and-chassis) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 069

**XDS intervention** · Like candidate

Only for a labelled ABS adaptation. The setting is independent of the mechanical VAQ unit. Stronger intervention uses more brake action.

1. Select → **03** → Security Access – 16 → `20103` → Do It! → **Adaptation – 10**. Record the original values before editing.
2. Find Expanded electronic differential lock or Erweiterte elektronische Differenzialsperre. Read the stored selection. Reported choices are Standard, Weak, Medium and Strong. Some datasets also list Not activated.
3. Select one supported intervention level and confirm with **Do It!**. Leave ESC coding and starting vibration reduction as recorded. If no channel appears, do not infer a byte from a Fabia or Golf.

**Check.** Confirm readback and rescan ABS. Observe normal cornering without provoking a loss of traction. Restore on unexpected braking or faults.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-blocage-electronique-du-differentiel-xds/) · [BRISKODA · XDS](https://www.briskoda.net/forums/topic/480139-is-there-a-vcds-mod-that-can-be-made-to-reduceeliminate-tramping/)

[↑ Topic](#dsg-and-chassis) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 070

**Steering assistance curve** · Like candidate

Read the current mode first. If selection_by_charisma is selected, keep it and use the factory driving profiles.

1. Select → **44** → Security Access – 16 → `19249` → Do It! → **Adaptation – 10**. Record the original values before editing.
2. Open Characteristic curve of steering assistance. Choose Comfort for more assistance or Dynamic for a firmer setting only where both are offered. Do not start a steering calibration. Save each new value with **Do It!** and confirm.

**Check.** Read back and check low-speed effort, return to centre and warning lamps in a clear area. Restore the recorded curve on any anomaly.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-modifier-la-durete-de-la-direction-assistee/)

[↑ Topic](#dsg-and-chassis) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 071

**Driving profile switchover** · Experimental

Experimental. This field belongs to steering assistance. Claims about accelerator sensitivity are anecdotal and no power gain is established.

1. Select → **44** → Security Access – 16 → `19249` → Do It! → **Adaptation – 10**. Record the original values before editing.
2. Record Driving profile switchover. If the stored setting is Incremental / controlled over time, the documented alternative is Direct / controlled over threshold value. Select only the matching labelled option. Save each new value with **Do It!** and confirm.

**Check.** Compare identical manoeuvres in the same DSG and drive modes. If the goal is pedal response, log pedal position and torque demand separately in 01. Restore if inconclusive.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-augmenter-la-sensibilite-de-laccelerateur/) · [BRISKODA · owner report](https://www.briskoda.net/forums/topic/495647-octavia-3-12-tsi-hesitation-in-1st-gear/?comment=5563711&do=findComment)

[↑ Topic](#dsg-and-chassis) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 072

**Brake disc drying** · Conditional

Only with an exact ABS dataset match and a labelled drying function. Source login applies to this function only.

1. Select → **03** → Security Access – 16 → `40304` → Do It! → **Adaptation – 10**. Record the original values before editing.
2. Find Brake disc drying or Bremsscheibentrocknung. Record the level. The source lists weak, medium, strong and inactive. Use a documented enabled level for the fitted brakes. Retain the original when uncertain. Save each new value with **Do It!** and confirm.

**Check.** Read back and check ABS faults. The function can operate without an obvious indication. Avoid inferring performance from pedal feel.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-sechage-des-disques-de-frein/)

[↑ Topic](#dsg-and-chassis) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 073

**DSG coasting configuration** · Conditional · **Read only**

Read only. A DSG and paddles alone do not establish Eco or sailing support.

1. Select → **19**. Leave all values as found.
2. Inspect Coding 07 → Long Coding Helper for byte 9 bit 4 FPA_Funktion_Freilauf_DefaultON and byte 12 bit 2 FPA_Funktion_Freilauf. Record the labels and close without saving.
3. Where a car actually has 13, also inspect its Sailing_function field. Use the existing Eco/Normal selector to compare behaviour when available.

**Check.** Record the selected mode and observed gear under normal lift-off. Keep unsupported profile flags unchanged.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-desactiver-le-mode-roue-libre/)

[↑ Topic](#dsg-and-chassis) · [Contents](#contents)

### Tweak 074

**ESC and ASR menu audit** · Conditional · **Read only**

Read only. ESC stabilises yaw and ASR limits wheelspin. An ASR Off menu entry alone does not establish ESC Sport.

1. Select → **03**. Leave all values as found.
2. Record the menu wording under CAR → ESC system. Read 03 identification, coding length, ASAM and current coding. Check named ESC options in Long Coding Helper without saving.
3. An older recipe replaces byte 29 wholesale. ABS software, coding length and equipment differ. No exact replacement byte is established for this car.

**Check.** Close coding without applying. Compare the menu wording with the handbook and record the original default after an ignition cycle.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-desactiver-lesp/) · [Wirer · switches](https://wirer.sk/o3_stredove-asr-set/2/)

[↑ Topic](#dsg-and-chassis) · [Contents](#contents)

### Tweak 075

**Haldex operating logic** · Other equipment

Other variant. Only for a 4×4 Scout, vRS or other AWD car with address 22. Skip on the 1.0 Like.

1. Select → **22** → **Adaptation – 10**. Record the original values before editing.
2. Choose Logic or Wiring logic in AWD. Record Standard, Increased traction or Less noise as available and select an applicable supported profile. Keep pump basic settings untouched. Save each new value with **Do It!** and confirm.

**Check.** Verify the stored profile and check AWD faults. A change here applies to the rear coupling.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-reglage-de-la-traction-haldex/)

[↑ Topic](#dsg-and-chassis) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 076

**Soundaktor volume** · Conditional

Other variant. Requires a fitted sound actuator, often on vRS.

1. Select → **A9** → **Adaptation – 10**. Record the original values before editing.
2. Choose Volume of structure-borne noise actuator. Record the percentage. Select a lower percentage or 0% for silence. Save each new value with **Do It!** and confirm.

**Check.** Compare the same engine speed and drive profile after restarting. Check A9 for faults.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-regler-le-volume-du-soundaktor/)

[↑ Topic](#dsg-and-chassis) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 077

**Driving profile display** · Conditional

Only for vehicles with activated profile selection and its gateway dataset. A menu alone cannot supply the function.

1. Select → **5F** → Security Access – 16 → `20103` → Do It! → **Adaptation – 10**. Record the original values before editing.
2. In Car_Function_Adaptations_Gen2 enable menu_display_charisma and menu_display_charisma_over_threshold_high. In Car_Function_List_BAP_Gen2 check the labelled Charisma entry 0x17, sometimes spelt charima, and its msg_bus. Use active and Infotainment data bus only on the matching configuration. Save each new value with **Do It!** and confirm.
3. For the cluster, open 19 → Coding 07 and set byte 8 bit 4 only if labelled Display for Drive Program Functions in Instrument Cluster.

**Check.** Reboot 5F, select a profile with the original control and check that screen and cluster agree. Roll back on a blank menu.

[VAG-Coding 13](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-driving-mode-mode-de-conduite-sur-mib2/) · [VAG-Coding 14](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-driving-mode-mode-de-conduite-sur-odb/)

[↑ Topic](#dsg-and-chassis) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 078

**Acoustic lock confirmation** · Conditional

Check local restrictions and existing alarm or horn support. Keep the keys outside while testing.

1. Select → **09** → Security Access – 16 → `31347` → Do It! → **Adaptation – 10**. Record the original values before editing.
2. In Acknowledgement signals enable Akustische Rueckmeldung global and Menuesteuerung akustische Rueckmeldung. Set Akustische Rueckmeldung verriegeln to Yes. Set entriegeln to Yes only if unlock feedback is wanted. Save each new value with **Do It!** and confirm.
3. On a supported horn configuration select Akustische Rueckmeldung Signalhorn and the short duration kurz if offered. Leave the alarm configuration intact.

**Check.** Enable the acknowledgement option under CAR → Opening and closing. Test one lock and unlock and confirm the doors lock properly.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-confirmation-de-verrouillage-deverrouillage-des-portieres-bip-klaxon/) · [VAGData](https://vagdata.de/octavia-5e/)

[↑ Topic](#locks-and-accessory-equipment) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 079

**Horn with ignition off** · Conditional

Only if the additional function is present and permitted.

1. Select → **09** → Security Access – 16 → `31347` → Do It! → **Adaptation – 10**. Record the original values before editing.
2. Find Signalhorn ohne KL 15 under Additional functions. Set active for parked operation. Record any existing alarm dependency. Save each new value with **Do It!** and confirm.

**Check.** Verify with one brief permitted test and recheck ordinary horn operation with ignition on.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-desactiver-klaxon-sans-le-contact/)

[↑ Topic](#locks-and-accessory-equipment) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 080

**Pulsing start button** · Conditional

Facelift with a compatible illuminated start button and access/start controller.

1. Select → **05** → Security Access – 16 → `20103` → Do It! → **Adaptation – 10**. Record the original values before editing.
2. Activate ZAT_illumination_concept_mybeat_clamp58xt and then ZAT_illumination_modus_mybeat_clamp58xt. Save each new value with **Do It!** and confirm.

**Check.** Leave the locked car asleep, unlock and observe the button before starting the engine.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-facelift-pulsation-bouton-demarrage-moteur/)

[↑ Topic](#locks-and-accessory-equipment) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 081

**Power tailgate from key** · Other equipment

Other variant. Requires a powered tailgate, controller 6D and functional obstacle detection.

1. Select → **6D** → Security Access – 16 → `12345` → Do It! → **Adaptation – 10**. Record the original values before editing.
2. Under Activation using rear lid opening button in remote key select Tap function for closing and set active. Retain the audible warning. Save each new value with **Do It!** and confirm.

**Check.** With the car empty and the opening completely clear, observe one closure and verify the stop command.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-fermeture-hayon-electrique-avec-telecommande/) · [BRISKODA · early 5E](https://www.briskoda.net/forums/topic/299424-octavia-iii-vcds-adaptations-tried-and-tested/)

[↑ Topic](#locks-and-accessory-equipment) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 082

**Power tailgate from cabin** · Other equipment

Other variant. Requires a powered lid and working interior release switch.

1. Select → **6D** → Security Access – 16 → `12345` → Do It! → **Adaptation – 10**. Record the original values before editing.
2. Under Activation using rear lid remote unlocking switch choose Tap function for closing and set active. Save each new value with **Do It!** and confirm.

**Check.** Check the cabin switch while stationary with a clear view of the lid. Confirm stop and reopen functions.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-fermeture-hayon-electrique-avec-bouton/) · [BRISKODA · early 5E](https://www.briskoda.net/forums/topic/299424-octavia-iii-vcds-adaptations-tried-and-tested/)

[↑ Topic](#locks-and-accessory-equipment) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 083

**Door exit lamps** · Retrofit

Retrofit. Confirm wiring first. The two sides can have different bit assignments.

1. Select → **42** → **Coding – 07 → Long Coding Helper**. Record the original coding before editing.
2. Find door_exit_light in 42. Wirer reports byte 1 bit 2 on the driver side. Enable it, exit the helper and press **Do It!**. Repeat in 52 only for the same label, reported at byte 1 bit 3. Stop if it maps to a different function.

**Check.** Open one door at a time in darkness. Check that the corresponding light switches off with that door and inspect door faults.

[Wirer · warning lights](https://wirer.sk/o3_led-varovne/) · [Wirer · projectors](https://wirer.sk/o3_led-projektor/)

[↑ Topic](#locks-and-accessory-equipment) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 084

**Inside door handle lighting** · Retrofit

Retrofit. Verify the actual door labels because another Wirer article assigns the same passenger bit to exit lights.

1. Select → **42** → **Coding – 07 → Long Coding Helper**. Record the original coding before editing.
2. Find inside_door_handle_light in 42 and 52. The handle article reports byte 1 bit 3 on both doors. Enable only the explicitly named handle field in each controller. If labelled door_exit_light instead, stop. Exit the helper, review the changed bits and press **Do It!**.

**Check.** Turn on position lights and check both handles, dimmer response and door warning lights. Restore both door codings if functions conflict.

[Wirer · handles](https://wirer.sk/o3_led-klucky-interier/3/)

[↑ Topic](#locks-and-accessory-equipment) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 085

**Register a replacement battery** · Like candidate

Only after replacement, with battery monitoring and a UDS gateway exposing Battery adaptation. Save the original four fields and have the new label available.

1. Select → **19** → **Adaptation – 10**. Record the original values before editing.
2. Search IDE03256. Enter rated battery capacity in Ah (MAS06105 or MAS04490) and select the fitted technology (MAS06106). AGM may appear as Fleece. Choose EFB for an EFB battery. Save each field with **Do It!** before selecting the next one.
3. Save manufacturer (MAS06107 or MAS03159) in the controller’s format, then the actual new serial (MAS06108 or IDE00010). Save and read each field back. Stop for missing identification or a different interface.

**Check.** Cycle ignition and read all four values and faults. Correct any transcription error against the installed battery. Restore the old identity only if the old battery is physically refitted.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-reprogrammer-une-nouvelle-batterie/) · [Ross-Tech · battery](https://wiki.ross-tech.com/wiki/index.php/Battery_Replacement) · [Wirer · battery](https://wirer.sk/o3_servis-akumulator/)

[↑ Topic](#locks-and-accessory-equipment) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 086

**Compass in the cluster** · Conditional

Requires a compatible navigation source. Bolero projection alone is insufficient.

1. Select → **17** → **Coding – 07 → Long Coding Helper**. Record the original coding before editing.
2. If labelled Navigation / Compass, set byte 10 bit 6. If the function is instead exposed in Adaptation 10, activate Navigation / Compass there. Use only one route. Exit the helper, review the changed bits and press **Do It!**.
3. Choose Compass indicator in Adaptation to select the supported display position if present.

**Check.** Check outside with GPS reception and a valid heading. Revert if the readout stays empty.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-affichage-boussole-sur-lodb/)

[↑ Topic](#navigation-and-other-equipment) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 087

**Offroad information screen** · Other equipment

For compatible navigation MIB2 with compass data, such as Amundsen. Skip on the scanned Bolero unless a compatible navigation source is established.

1. Select → **5F** → Security Access – 16 → `20103` → Do It! → **Adaptation – 10**. Record the original values before editing.
2. Activate Car_Function_List_BAP_Gen2 → compass_0x15. In Car_Function_Adaptations_Gen2 enable menu_display_Compass and the matching over_threshold_high field. Save each new value with **Do It!** and confirm.

**Check.** Restart and open CAR → Selection → Offroad. Check live compass data. Revert if the application is unavailable.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-activer-mode-off-road-du-mib2/)

[↑ Topic](#navigation-and-other-equipment) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 088

**Virtual Cockpit vRS tubes** · Other equipment

Facelift digital cluster only. The reference car has analogue gauges.

1. Select → **17** → **Adaptation – 10**. Record the original values before editing.
2. Choose Tube illustration. Select Version 3 if identified as vRS. Version 2 is the source’s standard example. Save each new value with **Do It!** and confirm.

**Check.** Cycle ignition and verify both gauges, units and menu navigation.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-facelift-affichage-vrs-du-virtual-cockpit/)

[↑ Topic](#navigation-and-other-equipment) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 089

**High beam assist memory** · Other equipment

Other variant. Requires a working high-beam assistant and compatible camera or mirror.

1. Select → **09** → Security Access – 16 → `31347` → Do It! → **Adaptation – 10**. Record the original values before editing.
2. Under Assistance light functions search Fernlichtassistent Reset. Choose not active so the selection is retained. Save each new value with **Do It!** and confirm.

**Check.** In AUTO select the assistant and check its indication after restarting. Confirm manual override while parked.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-assistant-feux-de-route-light-assist-toujours-actif/)

[↑ Topic](#navigation-and-other-equipment) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 090

**Lane Assist preference memory** · Other equipment

Other variant. For an already commissioned 5Q0 or 3Q0 camera where permitted. Skip on the Like.

1. Select → **A5** → Security Access – 16 → `20103` → Do It! → **Adaptation – 10**. Record the original values before editing.
2. Find Personalization of lane departure warning Cl. 15 on. Select Last setting. For the separate 2Q0 implementation inspect Coding 07 → byte 9 bits 0–1 only if the helper explicitly lists Configuration_for_lane_departure_warning_Kl15. Choose Last_setting (03) instead of the adaptation route. Save each new value with **Do It!** and confirm.

**Check.** Enable the assistant and restart. Confirm the selected status and no new A5 or steering faults. Keep the factory default where required.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-activer-la-fonction-memoire-du-lane-assist/)

[↑ Topic](#navigation-and-other-equipment) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 091

**ACC switch step selection** · Other equipment · **Read only**

Read only on unfamiliar radar versions. The Like has conventional cruise control.

1. Select → **13**. Leave all values as found.
2. On an ACC car look for Operation Mode in Adaptation or Operation Mode 2 at byte 2 bit 6 in Coding 07. The article reports different access codes by controller. Record the label and current mode without writing.

**Check.** Check whether the existing stalk already supports small increments. Follow the specific radar documentation before any change.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-facelift-regler-la-commande-acc-par-increments-de-1-km-h/)

[↑ Topic](#navigation-and-other-equipment) · [Contents](#contents)

### Tweak 092

**Air Care activation** · Experimental

The [Like baseline](COMPATIBILITY.md#lecturas-previas) already matches the published field value. Check the climate screen and [memory option](#tweak-013) first. A 2017 Combi report lists Climatronic software 1403 or later, Gateway 1244/2244 or later in its series and MIB STD2/HIGH2 from MY17. Match the family and installed filtration equipment first.

1. Select → **08** → **Coding – 07 → Long Coding Helper**. Record the original coding before editing.
2. Look for the named filtering_interior_air field in byte 15 bits 5–6. Choose Installed (20 hex in the field). Preserve the rest of byte 15, particularly personalisation. Do not write 20 over the entire byte. Exit the helper, review the changed bits and press **Do It!**.

**Check.** Cycle the car ignition fully. Check the climate screen for the Air Care control and actual operation. Restore the original field if the control is absent or 08 logs a fault.

[DRIVE2 · Air Care](https://www.drive2.ru/l/570376056029053218/)

[↑ Topic](#additional-equipment-and-retrofit-checks) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 093

**Driver personalisation on the facelift** · Experimental

Conditional. Only for v1.x-capable 09, 17 and 08 with matching fields. Back up linked settings. Pre-facelift BCM coding is different.

1. Select → **09** → Security Access – 16 → `31347` → Do It! → **Adaptation – 10**. Record the original values before editing.
2. In Personalization record the complete group before writing. Set Profil_Variant to Konto (v.1.x), Anzahl_Benutzerkonten to 4, Personalisierung_aktiv to active and Personalisierung_Profilfunkion to Profiles Active. Confirm each change individually with Do It! before moving on.
3. Enable Aktivierungsoption_im_HMI-Menue_sichtbar, Benutzerkontenverwaltung_in_HMI-Menue_sichtbar and Personalisierungsfunktionen_in_HMI-Menue_sichtbar. Only on the documented layout set PSO_FSG_Setup2_Bit_1 active and PSO_FSG_Setup2_Bit_4 inactive.
4. In 17 → Coding 07 enable byte 10 bit 0 Personalisation. In 08 → Coding 07 choose Personalisation enabled in byte 15 bits 3–4 (08 hex field). If A5 or memory seat 36 is present, identify the matching personalisation version before starting. The source also describes A5 byte 13 bits 3–5 Version 1.x and 36 byte 9 bits 1–2 active.

**Check.** Cycle ignition and create a test account. Change a harmless preference and switch accounts. Remove the test account and restore all fields if persistence fails.

[VAG-Coding 35](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-facelift-activer-la-personnalisation-du-profil-conducteur/) · [VAG-Coding 119](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-activer-la-personnalisation-du-profil-conducteur/)

[↑ Topic](#additional-equipment-and-retrofit-checks) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 094

**Plate lamps with tailgate open** · Conditional

Only for Leuchte25KZL HA59 with an unused C function and compatible paired D slot.

1. Select → **09** → Security Access – 16 → `31347` → Do It! → **Adaptation – 10**. Record the original values before editing.
2. Set Lichtfunktion C 25 to Heckdeckel offen. Set Dimmwert CD 25 to 100 and Dimming Direction CD 25 to maximize on the matching scale. Preserve A and B. Save each new value with **Do It!** and confirm.

**Check.** Open and close the boot with exterior lights off, then verify ordinary plate lights with sidelights on.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-eclairage-plaque-dimmatriculation-coffre-ouvert/)

[↑ Topic](#additional-equipment-and-retrofit-checks) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 095

**Cluster lighting with position lamps** · Conditional

Only for a cluster offering the named algorithm. Gauge lighting can be mistaken for dipped beam operation.

1. Select → **17** → **Adaptation – 10**. Record the original values before editing.
2. Read Illumination_algorithm → Scale_switching_algorithm. If Parking Light and lds are available, the documented alternative is lds. Save each new value with **Do It!** and confirm.

**Check.** Check dial light with the switch at 0, position lights, AUTO and dipped beams. Confirm the normal warning to switch on headlights still appears.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-activer-leclairage-compteur-avec-feux-de-position/)

[↑ Topic](#additional-equipment-and-retrofit-checks) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 096

**Rear fog reminder speed** · Conditional

Requires an existing speed-based rear fog warning.

1. Select → **09** → Security Access – 16 → `31347` → Do It! → **Adaptation – 10**. Record the original values before editing.
2. Find Aussenlicht_Heck → Nebelschlusslicht Warngeschwindigkeit. Record the current km/h and select a lower supported nonzero threshold. Save each new value with **Do It!** and confirm.

**Check.** Check readback and normal fog telltale operation. Only observe the reminder when conditions call for rear fogs.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-desactiver-lavertissement-du-feu-antibrouillard-arriere/)

[↑ Topic](#additional-equipment-and-retrofit-checks) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 097

**Dual rear fog assessment** · Conditional · **Read only**

Read only on the Like. LED rear lights alone do not prove a second fog emitter or approved configuration.

1. Select → **09**. Leave all values as found.
2. Read Adaptation → Leuchte26NSL LA72 and Leuchte27NSL RC6. Record Lichtfunktion A, Lasttyp and Dimmwert AB for each. Check the fitted lamp assemblies and trailer suppression logic.
3. Compare the labels for left and right traffic with the actual lamp functions. BRISKODA reports a different layout on some later cars. Preserve the existing traffic-side logic unless the correct market configuration is established.

**Check.** Use a helper to observe normal rear fog behaviour while parked. If the second emitter is absent, mark as hardware-dependent.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-activer-les-deux-feux-antibrouillard-arriere/) · [BRISKODA · early 5E](https://www.briskoda.net/forums/topic/299424-octavia-iii-vcds-adaptations-tried-and-tested/) · [BRISKODA · July 2017 FL](https://www.briskoda.net/forums/topic/484971-july-2017-fl-sel-vcds-adaptations-don%E2%80%99t-work/)

[↑ Topic](#additional-equipment-and-retrofit-checks) · [Contents](#contents)

### Tweak 098

**Xenon presentation mode** · Other equipment

Other variant. Requires a compatible xenon range controller at 55. Halogen headlamps on the Like exclude this route.

1. Select → **55** → Security Access – 16 → `20103` → Do It! → **Adaptation – 10**. Record the original values before editing.
2. Select Presentation mode and set active. Stay within Adaptation and leave basic headlamp adjustment untouched. Save each new value with **Do It!** and confirm.

**Check.** Observe the startup sweep facing a wall, then confirm normal levelling and a clean fault scan.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-xenon-presentation-mode/)

[↑ Topic](#additional-equipment-and-retrofit-checks) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 099

**Columbus MIB1 WLAN hotspot** · Other equipment

Other variant. Requires a WLAN-capable first-generation Columbus and supported data connection.

1. Select → **5F** → Security Access – 16 → `20103` → Do It! → **Adaptation – 10**. Record the original values before editing.
2. Enable WLAN, Vehicle configuration → WIFI_Hotspot and Vehicle configuration → UPnP. Save separately. Save each new value with **Do It!** and confirm.
3. In 5F → Coding 07 inspect byte 15 bit 4 and byte 24 bit 3. Apply the reported enabled states only if both are identified as the corresponding wireless functions.

**Check.** Restart 5F. Configure a protected hotspot and verify a client can connect. Restore all changed values if the menu is missing.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-activer-wlan-pour-columbus-mib1/)

[↑ Topic](#additional-equipment-and-retrofit-checks) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 100

**Facelift LED eyebrow check** · Conditional · **Read only**

Read only. Applies to a matching facelift strip, independent of the rear LED specification.

1. Select → **09**. Leave all values as found.
2. In Adaptation inspect the Leuchte16BLK and Leuchte17TFL groups. Record Lichtfunktion C16/C17 and Dimmwert CD16/CD17 plus any turn signal functions in the paired slots. Only a verified strip and matching output map establish applicability.

**Check.** Observe DRLs, indicators and dipped beams separately. Do not use the strip recipe for the H7 dipped-beam circuit.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-facelift-feux-de-jour-cils-eyelashes-toujours-allumes/)

[↑ Topic](#additional-equipment-and-retrofit-checks) · [Contents](#contents)

### Tweak 101

**Blade service angle** · Conditional · **Read only**

Read only until the wiper geometry and allowed travel are known.

1. Select → **09**. Leave all values as found.
2. Search Adaptation for Service Position and confirm that the unit is degrees. The published 170.49° belongs to a particular setup. Record your value and exit.

**Check.** Use the ordinary service menu with arms down and verify the blades clear the bonnet. Resolve mechanical alignment before any recalibration.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-angle-des-essuie-glaces-en-mode-service-position/)

[↑ Topic](#additional-equipment-and-retrofit-checks) · [Contents](#contents)

### Tweak 102

**Auto Hold equipment check** · Other equipment · **Read only**

Read only. Hill Start Assist and the DSG creep function do not establish Auto Hold equipment.

1. Select → **03**. Leave all values as found.
2. Check for a dedicated Auto Hold switch, compatible brake hardware and AUTO HOLD functional status in 03 → Adaptation. The generic article lists Last setting, Never active and Always active. If hardware is absent, stop.

**Check.** Record the equipment result. For normal hill starts use the Hill Start Assist entry.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-assistant-du-maintient-du-vehicule-hold-assist/)

[↑ Topic](#additional-equipment-and-retrofit-checks) · [Contents](#contents)

### Tweak 103

**Start/Stop inhibition diagnosis** · Like candidate · **Read only**

Read only. Especially relevant after battery work.

1. Select → **19**. Leave all values as found.
2. Open Advanced Measuring Values in 19 and search start/stop, battery charge and inhibit. Record requested and actual status. In a separate session check 01 for release conditions, temperatures and load.
3. Read Start/Stop voltage limit in 19 → Adaptation if available. The source reports threshold workarounds with gateway exceptions. Preserve the factory battery and temperature protections.

**Check.** Compare a cold start with a fully warm drive under similar HVAC demand and record the displayed reason.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-desactivation-du-start-stop/)

[↑ Topic](#additional-equipment-and-retrofit-checks) · [Contents](#contents)

### Tweak 104

**Memory seat easy entry** · Other equipment

Other variant. Requires a commissioned memory seat with clear travel, position limits and a compatible 5F.

1. Select → **36** → **Coding – 07 → Long Coding Helper**. Record the original coding before editing.
2. Enable Easy_Entry_front at byte 3 bit 1 and automatic_func_key_memory_over_MMI at byte 9 bit 6 when labelled. Leave passenger controls alone unless a matching powered seat is fitted. Exit the helper, review the changed bits and press **Do It!**.
3. In 5F → Security Access 16 → 20103 → Adaptation 10 enable Car_Function_List_BAP_Gen2 → driver_seat_0x10 and set its msg_bus to Comfort data bus. Enable menu_display_seat_configuration and its over_threshold_high partner in Car_Function_Adaptations_Gen2.

**Check.** With rear seats clear, enable easy entry in CAR. Observe a full travel and return cycle. Revert if the saved driving position is lost.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-facelift-easy-entry/)

[↑ Topic](#additional-5e-configurations) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 105

**Courtesy lighting with both lamp sets** · Other equipment

The source covers a different headlamp configuration with front fog lamps. Match both outputs and confirm the paired E/F slots are free.

1. Select → **09** → Security Access – 16 → `31347` → Do It! → **Adaptation – 10**. Record the original values before editing.
2. Set Coming Home Leuchten to Low Beam. Under Leuchte12NL LB45 set Lichtfunktion E 12 to Coming Home oder Leaving Home aktiv and Dimmwert EF 12 to 100. Repeat under Leuchte13NL RB5 using E 13 and EF 13. Save each new value with **Do It!** and confirm.

**Check.** Check approach, exit and ordinary fog lamp operation on both sides. Restore all five fields on mismatch.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-coming-leaving-home-avec-antibrouillard-xenon-et-led/)

[↑ Topic](#additional-5e-configurations) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 106

**DRL dimming during indication** · Conditional

Only for matching DRL outputs and permitted light behaviour. Verify unused E/F functions, lamp type and dimming scale.

1. Select → **09** → Security Access – 16 → `31347` → Do It! → **Adaptation – 10**. Record the original values before editing.
2. For Leuchte2SL VLB10 set Lichtfunktion E 2 to Blinken links aktiv (beide Phasen), Dimmwert EF 2 to 30 and Dimming Direction EF 2 to minimize. Save each new value with **Do It!** and confirm.
3. For Leuchte3SL VRB21 set Lichtfunktion E 3 to Blinken rechts aktiv (beide Phasen), Dimmwert EF 3 to 30 and Dimming Direction EF 3 to minimize.

**Check.** Check each side, hazard lights and return to normal intensity. Restore all six settings if any lamp extinguishes or behaves incorrectly.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-baisser-lintensite-des-feux-de-jour-drl-avec-les-clignotants/)

[↑ Topic](#additional-5e-configurations) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 107

**DRL settings menu** · Conditional

Article names Amundsen and Columbus. Bolero support remains uncertain. Keep required daytime lighting enabled.

1. Select → **09** → Security Access – 16 → `31347` → Do It! → **Adaptation – 10**. Record the original values before editing.
2. Search Tagfahrlicht for Aktivierung durch BAP oder Bedienfolge moeglich. Select active. Save each new value with **Do It!** and confirm.

**Check.** Reopen CAR → Lighting and check that the menu appears and daytime lights still function.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-activer-desactiver-les-feux-de-jour-drl-avec-lecran/)

[↑ Topic](#additional-5e-configurations) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 108

**Ambient colour menu** · Retrofit

For an existing multicolour installation with a populated colour list, compatible BCM and MIB. Physical strips require their own controller and wiring.

1. Select → **09** → Security Access – 16 → `31347` → Do It! → **Adaptation – 10**. Record the original values before editing.
2. In Interior light → light configuration set Ambientemenue mit alle Zonen and Ambient_Farbliste_HMI to active. Set Ambiente_Applikationsleisten_in_Instrumententafel to installed only for fitted dash strips. Activate Ambientemenue mit globalem aus if supported. Save each new value with **Do It!** and confirm.
3. Read the existing colour list without overwriting RGB values. Reboot 5F and open the ambient lighting menu. If the list is empty, revert and check the dataset.

**Check.** Choose two existing colours and compare the display and fitted zones. A colour change on the screen alone does not establish strip support.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-facelift-activation-ambient-light-couleurs/)

[↑ Topic](#additional-5e-configurations) · [Contents](#contents) · [Save and restore](#save-and-restore)

### Tweak 109

**High beam thresholds** · Other equipment · **Read only**

Other variant with calibrated camera and high beam assist.

1. Select → **A5**. Leave all values as found.
2. In Adaptation search Aktivierungsgeschwindigkeit für Fernlichtassistent and Geschwindigkeitsschwelle für Fernlichtempfehlung. Record both units and values. The source example is 57 and 27 km/h. Keep the approved settings for your camera.

**Check.** Ensure the installed function and manual override operate normally. A rain/light sensor cannot perform this detection.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-reglages-du-light-assist/)

[↑ Topic](#additional-5e-configurations) · [Contents](#contents)

### Tweak 110

**High beam assist configuration** · Other equipment · **Read only**

Other variant. A compatible forward sensor, matching lighting controller and approved dataset are essential.

1. Select → **09**. Leave all values as found.
2. For FL inspect Fernlicht_Assistent in 09 adaptations, including both menu-control fields and Extended_Fernlichtsteuerung. Identify whether the BCM or AFS controls high beam.
3. Check A5 coding for AFS_coding_Light_Assist (reported byte 21 bits 5–7). Older xenon instructions use a different BCM byte 2 layout. Stop on missing sensor or calibration.

**Check.** Record the installed PR equipment, camera and light controller. A menu alone cannot commission the system.

[VAG-Coding 122](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-facelift-activation-de-lassistant-feux-de-route-light-assist/) · [VAG-Coding 142](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-activation-de-lassistant-feux-de-route-light-assist/)

[↑ Topic](#additional-5e-configurations) · [Contents](#contents)

### Tweak 111

**Traffic sign recognition** · Other equipment · **Read only**

Other variant. Requires a suitable calibrated A5 camera and matching software, region and navigation support.

1. Select → **5F**. Leave all values as found.
2. Inspect Car_Function_List_BAP_Gen2 → traffic_sign_recognition_0x21, its bus and the two menu_display_road_sign_identification fields. Check 17 byte 5 bit 2 for Traffic Sign Recognition installed.
3. Inspect A5 for VZE. The early article uses byte 1, the facelift example byte 16 bit 4. Record the named field for the actual camera. Do not copy a camera coding string.

**Check.** Compare cluster warnings with the camera status. Distinguish navigation map signs from camera recognition.

[VAG-Coding 125](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-facelift-affichage-des-panneaux-sur-odb-virtual-cockpit/) · [VAG-Coding 132](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-affichage-des-panneaux-sur-odb/) · [VAGData](https://vagdata.de/octavia-5e/)

[↑ Topic](#additional-5e-configurations) · [Contents](#contents)

### Tweak 112

**Lane Assist commissioning check** · Other equipment · **Read only**

Other variant. Requires a calibrated assistance camera, compatible steering and matching datasets.

1. Select → **A5**. Leave all values as found.
2. Read A5 identification and look for the labelled HCA lane departure field. A 3Q0 example uses byte 16 bit 7, while other revisions differ. Inspect HCA_On_State, HCA_Warning_Intensity and Point_of_intervention where available.
3. Check the installation status in 44, 17, 5F and any fitted Park Assist. Stop if alignment, parameterisation or required equipment is missing. Keep driver inactivity monitoring intact.

**Check.** Save the controller list and calibration status. A menu preference can only be evaluated after commissioning.

[VAG-Coding 123](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-facelift-activation-du-lane-assist/) · [VAG-Coding 140](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-activation-du-lane-assist/) · [VAG-Coding 116](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-reglages-du-lane-assist/)

[↑ Topic](#additional-5e-configurations) · [Contents](#contents)

### Tweak 113

**Factory towbar integration** · Other equipment · **Read only**

Hardware required. Use the approved harness instructions for the vehicle and hitch type.

1. Select → **19**. Leave all values as found.
2. Read the installation list for 69 Trailer. Inspect Trailer installed in 01 and Networking trailer connection device in 09. Older BCMs may expose a coding flag instead.
3. Review 03 trailer stabilization and 10 Trailer Hitch installed. Check 13 if an ACC radar exists. A detachable hitch and fixed hitch can have different settings.

**Check.** Record faults with an approved trailer tester connected. Confirm lights, detection and parking sensor response before use.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-activer-lattelage-remorque-retrofit/) · [BRISKODA · part 2](https://www.briskoda.net/forums/topic/299424-octavia-iii-vcds-adaptations-tried-and-tested/page/2/)

[↑ Topic](#additional-5e-configurations) · [Contents](#contents)

### Tweak 114

**Trailer Assist prerequisites** · Other equipment · **Read only**

Other variant. Requires a compatible high camera, parking steering controller, towing hardware and correct calibration.

1. Select → **5F**. Leave all values as found.
2. Inspect Trailer_Assistant_0x36 and its bus in 5F. Check for Trailer Assist in 17 byte 12 bit 5, ARA optical in 6C byte 10 bit 3 and Trailer Assist in 10 byte 0 bit 3. Treat each as a label check only.

**Check.** A standard reversing camera plus rear parking sensors cannot supply automatic steering. Record missing hardware before planning a retrofit.

[VAG-Coding](https://www.vag-coding.fr/skoda/octavia-3-5e/octavia-3-5e-facelift-activation-du-trailer-assist/)

[↑ Topic](#additional-5e-configurations) · [Contents](#contents)
