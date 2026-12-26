# Design Rationale: Ethiopian Fintech HCI Prototype

## Overview

The prototype is aimed at a low-literacy Ethiopian adult accessing
capital market information on a mobile device for the first time. This
document records each design decision, the reasoning behind it, and
where published evidence supports it or cuts against it. None of these
decisions has been tested with users yet.

---

## Decision 1: Mobile-first, Android-first

**Decision:** The prototype is designed for mobile, with Android as the
intended platform. The screens use a 393×852px frame.

**Rationale:** In September 2026, Android accounted for about 95% of
mobile operating system usage in Ethiopia, measured from web traffic
(StatCounter, 2026). The screens use a mainly single-column layout, and
the main buttons are about 56px high so that they are easy to tap.

**Known limitation:** 393×852 is the screen size of the iPhone 15 and
iPhone 16, not of a typical Android phone. The layout still needs to be
checked on smaller, lower-cost Android screens.

---

## Decision 2: Icon-first navigation on the Home screen

**Decision:** The home screen presents three navigation options as
icons with no visible text labels on first load. Labels appear on tap.
The screenshot 02-Home shows the state after tapping.

**Rationale:** The aim is to let users choose an option without having
to read. Medhi et al. (2011) recommend graphical cues for low-literacy
users, and Medhi et al. (2007) found that semi-abstract drawings were
recognized better than complex abstract graphics. The label stays
available for users who want to confirm their choice in text.

**Evidence against this decision:** Srivastava et al. (2021) recommend
keeping text minimal and combining it with other modes, not removing
it. In a study of about 20 health workers in northern Ethiopia, 17
could not identify standard home, save and calendar icons, and those
who liked icons also wanted text with them (Belay & McCrickard, 2015).
Labels that are always visible may therefore work better.

**To be tested:** Whether the chosen icons (plant for portfolio, bar
chart for market, person for help) carry the intended meaning, and
whether hiding the labels helps or hurts.

---

## Decision 3: Color and arrow before amounts on the Portfolio screen

**Decision:** The Portfolio Overview screen leads with a large colored
circle (green = up, red = down) and a directional arrow. Below it, two
short lines in Amharic say that the share has risen and by roughly how
many kilograms of coffee. The birr amount is shown only after tapping a
button. The current Portfolio screens show the rising state only.

**Rationale:** This design assumes that the first thing a new investor
wants to know is directional: did my investment go up or down? The exact
amount comes second. Showing detail only on demand keeps the first
screen simple while keeping the full information available.

**Evidence against this decision:** Medhi et al. (2007) found that
participants recognized digits easily, and Srivastava et al. (2021)
recommend using numbers to convey information. Hiding the birr amount
may remove something users can already read.

**Known limitations:** Red is used as a signal for three different
things: a falling price, the sell button, and the line on two error
screens. Users may read it as a general warning. On the Market screen,
direction is shown by the color of a dot alone, with no arrow, which
does not work for users who cannot tell red from green.

---

## Decision 4: Locally meaningful units before birr amounts

**Decision:** On the Portfolio screens, a change in value is first
expressed as an equivalent in kilograms of coffee. The birr amount
appears on the next screen, next to the coffee equivalent. The Voice
Response screen does not follow this yet: it shows a percentage and a
birr amount only. Months of school fees are a second possible unit, not
shown in the current screens.

**Rationale:** This is a hypothesis: a familiar quantity may be easier
to interpret than an abstract change in the value of a share. None of
the studies cited in this document tests it. It is research question 2
of the planned study.

**Choice of unit:** Coffee (ቡና) was chosen on the assumption that it is
familiar to both urban and rural users. That assumption has not been
tested.

**Known limitations:** The equivalents in the screens are illustrative
and are not calculated from a current coffee price. Coffee prices also
change, so the same birr amount would equal a different quantity of
coffee at different times. A working version would need a price source
and a rule for updating it.

---

## Decision 5: Voice query interface

**Decision:** A microphone button appears on the Home, Portfolio and
Market screens. It opens a screen where the user can ask a question in
spoken Amharic.

**Rationale:** Medhi, Gautama and Toyama (2009) compared three
money-transfer interfaces with 58 non-literate and semi-literate
participants in India. None of the 20 participants using the text
interface completed the task, compared with 13 of 18 using the spoken
dialog and all 20 using graphics with voice instructions. The spoken
dialog was faster and needed less help than the graphical version. Voice
is therefore offered alongside the graphical interface, not instead of
it.

**Limits of this evidence:** Those interfaces guided participants
through one money-transfer task. This prototype lets users ask open
questions, which is a different kind of interaction, so the study
motivates this decision but does not validate it.

**Known limitations:** The prototype contains no speech recognition, and
no voice test has been run. The plan is a Wizard of Oz test, in which a
researcher produces the responses by hand. Medhi et al. (2009) ran their
spoken-dialog system in the same way. Medhi et al. (2011) also recommend
voice annotation wherever possible. Apart from the voice response, the
current screens show no way to hear the on-screen text read aloud.

---

## Decision 6: Three distinct error states

**Decision:** The prototype handles three error types separately: no
internet connection, session timeout, and unknown general error. Each
has its own picture and message, and at least one action to take next.

**Rationale:** Each error needs a different response from the user:
check the connection, sign in again, or, when the cause is unknown, try
again or call support. One generic screen would leave the user to work
out which applies.
Srivastava et al. (2021) recommend clear, jargon-free error messages
that say how to resolve the problem. Splitting errors into these three
types is a design judgment.

**Phone number:** Among the error screens, the support number appears
only on the general error, because that is the only case where the app
cannot tell the user what went wrong. The number is also on the Help
screen.

---

## Decision 7: No onboarding tutorial

**Decision:** The onboarding screen contains a short welcome message and
a single start button. There is no feature walkthrough or tutorial.

**Rationale:** A tutorial made of written instructions would depend on
the reading that this design tries to avoid. The Help screen gives a
short visual reference instead.

**Evidence against this decision:** This argument applies to written
tutorials, not to all tutorials. Srivastava et al. (2021) recommend help
tutorials in audio and video. In Medhi et al. (2009), the graphical
interface included an introductory video with a tutorial, and the
authors suggest that it helped participants understand the service. A
short audio or video introduction may work better than none.

**Known limitation:** Medhi et al. (2007) argue that help must be
available on every page. In the current screens, Help is an option on
the Home screen only.

---

## Limitations of This Design Process

This prototype was designed without direct input from the target user
population. All design decisions reflect the designer's interpretation
of existing literature and prior experience building financial
interfaces for Ethiopian users.

The comparison of text, voice and graphical interfaces cited here was
done in India. Whether its results hold in Ethiopia is an open question.

The current screens cannot answer the research questions on their own.
The Portfolio Overview states the direction in words as well as with
color and an arrow, so a correct answer would not show which of them the
participant used. Each research question needs a comparison version (for
example, birr only, or text navigation only) that has not been designed
yet.

The planned usability study is meant to surface the ways in which these
decisions are wrong, not to confirm that they are right. Institutional
support and ethics review are required before it can be conducted
responsibly.

---

## References

- Belay, E. G., & McCrickard, D. S. (2015). Comparing literature claims
  and user claims for mobile user interface design: A case study
  considering m-health application. *IEEE CTS 2015*, 418–425.
  https://doi.org/10.1109/CTS.2015.7210460
- Medhi, I., Gautama, S. N. N., & Toyama, K. (2009). A comparison of
  mobile money-transfer UIs for non-literate and semi-literate users.
  *Proceedings of CHI 2009*, 1741–1750.
  https://doi.org/10.1145/1518701.1518970
- Medhi, I., Patnaik, S., Brunskill, E., Gautama, S. N. N., Thies, W., &
  Toyama, K. (2011). Designing mobile interfaces for novice and
  low-literacy users. *ACM Transactions on Computer-Human Interaction*,
  18(1), Article 2. https://doi.org/10.1145/1959022.1959024
- Medhi, I., Sagar, A., & Toyama, K. (2007). Text-free user interfaces
  for illiterate and semiliterate users. *Information Technologies and
  International Development*, 4(1), 37–50.
- Srivastava, A., Kapania, S., Tuli, A., & Singh, P. (2021). Actionable
  UI design guidelines for smartphone applications inclusive of
  low-literate users. *Proceedings of the ACM on Human-Computer
  Interaction*, 5(CSCW1), Article 136. https://doi.org/10.1145/3449210
- StatCounter Global Stats (2026). Mobile operating system market share
  in Ethiopia, September 2026.
  https://gs.statcounter.com/os-market-share/mobile/ethiopia
