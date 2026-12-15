# Did it really focus?

An agent for challenge 3.22. It runs the UCF browser TEM with the page's own keys, looks at the camera picture, and
must prove the focus from that picture or say "cannot tell". Version 7, 16 December 2026.

## Use it
Open https://did-it-really-focus.base44.app, choose a fault and press **Start the agent**. There is nothing to install
and no account or key. Use Chrome on a computer with a graphics chip.

To run the page from this folder, without Claude:

    cd web
    python -m http.server 8000

Then open http://localhost:8000 in Chrome.

To put your own copy online with Claude: import this repository in Cloudflare (Workers & Pages, Create application, GitHub),
then add a secret named `ANTHROPIC_API_KEY` to the Worker. `wrangler.jsonc` holds all other settings.

## How the live run works
1. Set up: camera window (F8), MAG and EXPOSURE.
2. The chosen fault is set secretly. The agent is not told.
3. FOCUS is turned to the target. A simple agent would stop here.
4. Check: two looks at the gold edges, 40 nm of focus apart.
5. Fix with STIG and FOCUS, then check again, up to five times.
6. Claim "in focus" only if the picture proves it. Otherwise say so.

## Claude decides, the picture proves
With "Claude looks and explains", Claude replaces the fixed rules in steps 4 to 6. At each step it gets two pictures, the camera
view and the button panel, plus a list of what it has done so far. It says what it sees, gives its judgement by eye, and picks
one tool:

`measure_edges`, `turn_knobs`, `press_blank_button`, `claim_in_focus` or `say_cannot_tell`.

`claim_in_focus` is accepted only if a measurement made after the last change proves it. Otherwise the page stops the claim and
Claude must go on. Claude is never told the secret fault. If Claude cannot be reached, the fixed rules take over.

The call runs in `worker/index.js`, a Cloudflare Worker (Claude Opus 5.5 through the Anthropic API). The key is the secret
`ANTHROPIC_API_KEY`; it never reaches the browser. Limits: 900 decisions a day for everybody together, 200 for one visitor. The
Worker accepts only pictures and a fixed list of step types, no free text.

`web/study.html` asks Claude to judge 60 pictures by eye (20 good, 40 bad) and compares the answers with the truth.

Tested so far (15 December):
- Real Claude (Sonnet 5, through Base44), beam secretly off: it saw a black picture, read that BLANK was ON, switched the beam
  back on and asked for a measurement, which proved the focus. The test credit then ran out and the fixed rules finished the run.
- A stand-in that always claims success, both faults set: its false claim was stopped once, and the run ended truly in focus.
- The path through the Anthropic API has been tested only with a stand-in server so far.

After the run, a referee compares the claim with what was secretly set. The agent never sees those values.

## Files
- `web/agent.js`: presses keys, looks, decides.
- `web/edge_checker.js`: the gold-edge check used in the live run.
- `web/film_checker.js`: the carbon-film check, used for real photos under "Check my photo".
- `web/sim.html`: the UCF simulator. Only its drawing is changed, so that the picture can be read (see `python/patch_sim.py`).
- `web/evidence.html`: quiz, recorded runs and test results.
- `worker/index.js`: the small server part that asks Claude.
- `web/study.html`: the "by eye" test.
- `python/`: the original Python version of the same checks, and `check_image.py` for photos.
- `live_runs/`, `real_images/`, `results/`: recorded evidence.

The web checkers were compared with the Python ones. The edge check gave identical numbers on 72 fresh image pairs. The
film check agreed within 3 nm of astigmatism on six real images.

## Results
"Bad" means true focus more than 20 nm from the -60 nm target, or true astigmatism above 20 nm.

| Test | Bad images wrongly passed | Good images accepted |
|---|---|---|
| Large faults, lab particle (120 trials) | 0 of 80 | 40 of 40 |
| Small faults, 0 to 60 nm (120 trials) | 3 of 76, all within 4 nm of the limit | 43 of 44 |
| Eight unseen particles (48 trials) | 0 of 32 | 16 of 16 |
| Two unseen tiny particles (12 trials) | 0 of 8, "cannot tell" each time | 0 of 4, "cannot tell" each time |
| Both checkers, gold edges or film in view, new samples (72 trials) | 0 of 48 | 21 of 24 |
| Both checkers, little or no film (54 trials) | 0 of 36 | 1 of 18, 44 of the 54 trials "cannot tell" |
| Recorded Python runs on the page | 4 of 4 reached focus | |

Seven runs of the public web page in Chrome on a Windows laptop with Intel HD 4600 graphics, 15 December 2026, are in
`results/web_page_runs.csv`. All seven claims were true, in 38 to 76 seconds each. They cover every choice on the page.
Earlier runs that day exposed faults in the page itself (reading the picture, starting a second run, and the sign of height in
the referee); these were fixed. The checking rules were not changed.

Photograph check on simulated film with known answers: 8 of 8 healthy cleared, 8 of 8 faulty caught, size within 2 nm.

Real images: astigmatism of 206 to 226 nm, 38 to 45 degrees, in all six. The true value was not measured when they were
taken. The scale bar and an ImageJ calibration differ by about 8%, which would lower the values to about 175 to 192 nm.

In the 120 large-fault trials, trusting the focus knob passed 80 of 80 bad images and trusting the monitor 40 of 80.

## Known limits
- It needs straight gold edges or bare carbon film. The live page draws film too smoothly, so the live agent uses edges only.
- With a very tiny gold particle the combined check rejected 3 good pictures; it should have said "cannot tell".
- One photograph cannot show whether it is over or under focus.
- The limit that rejects diffraction patterns was set from one example.
- The trials ran in the page's own engine from Python. The four recorded runs used the page itself, from a local copy.
- Claude has made only two real decisions so far. How often it judges wrongly by eye has not been measured yet.

## Licence
The simulator is by Chase Brown, University of Central Florida: https://github.com/cab-ucf/tem_sim, GPL-3.0-or-later,
revision 1cd7776. This project is released under the same licence. See `LICENSE`.
