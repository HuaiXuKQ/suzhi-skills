# Photorealistic People Media

## Choose the aesthetic line before generating

- Name the line before generating or comparing, and judge only within that line. Polished sweet or glamour work is judged on refined styling and finish, while candid real-life work is judged on ordinary light, imperfect framing and unposed behaviour, so never rank one line against the other as if they were the same goal.

- Write the prompt for the chosen line instead of mixing both. A candid prompt deletes refined and editorial wording and adds a plausible photographer, an action caught midway, an uncleared background with ordinary objects and passersby who behave naturally, and small framing or focus mistakes.

- Specify a glamour outfit as a designed garment with cut, fabric, colour and detail rather than a vague label such as sexy clothes. Vague labels invite the model to fall back on tacky stock styling and to change the face while it changes the outfit.

## Treat prompt writing as the craft

- Own the prompt and the reference quality instead of asking the user to supply better material. When a reference result is stronger, diagnose whether the gap is prompt structure, anchor quality, model choice, take count or selection, and state that diagnosis with the cost and odds of closing it rather than promising parity.

- Build each prompt from concrete, checkable parts covering identity, face and hair, body proportions, outfit construction, pose and action logic, scene contents, light source, camera position and capture texture. Replace abstract praise words with those parameters, because the model improvises wherever the prompt stays abstract.

- Write a detailed still prompt in sections that each own one job, such as identity, hair and makeup, body, outfit, pose, expression and gaze, scene, camera and composition, and light and texture. Detail locks composition only when every section names visible facts, so length alone is not the goal and a section that repeats praise words adds nothing.

- State left and right from the viewer's perspective, the exact gaze target, and how each hand grips and orients its tool. A writing, eating or crafting shot fails on those relations first, so name where the eyes look, which hand holds what and at what angle, and which way any paper, screen or text faces before generating.

- Learn prompt structure from references without copying their subject or applying one forwarded method as a fixed rule. Combine what several sources prove, keep your own scene and story idea, and drop techniques that do not serve the chosen line.

- Iterate the prompt itself across takes. Keep the version that produced each result, change one variable at a time, compare the outcomes, and carry the winning wording forward so improvement is repeatable rather than luck.

- Route each job to the tool whose verified strengths fit it instead of defaulting to one service. Multi-shot dialogue and rich scenes, a single close shot with micro-expression, direct text-to-video with a small action, and an ornate reference still are different jobs, and the same prompt succeeding on another image model is evidence for routing the reference there while you keep prompt writing and selection.

- Show one proof still before claiming a confidence level or generating a batch on a new prompt or method. A percentage without an image invites the user to test the claim, and one proof frame settles it cheaper than a set built on an unproven wording.

- Open a reference-based prompt with a skin lock when the model keeps whitening or smoothing the face. State that reference skin tone and texture stay unchanged with no beautifying filter, delete praise words that order lightening or polishing, describe brightness as room light rather than glow on the face, and ask for neutral white balance on skin in warm scenes. Change only the skin wording in that test.

## Lock an anchor still first

- Generate or choose one anchor still before animating, even when the user asked only for video. A still lets the user judge face, body, clothing, room and light while changes are still cheap.

- Show the anchor and get a keep or replace decision before spending video generations on it. Keep the rejected and kept versions apart so a later step never animates the wrong one.

- Write the realism into concrete capture details instead of repeating the word photorealistic. Name skin texture and small imperfections, flyaway hair, fabric behaviour, uneven natural light, ordinary room detail, and the phone or camera character the user wants.

- Request capture flaws in the prompt when a phone look is wanted, such as slight handheld movement, focus breathing, denoising softness and platform compression. Say plainly that heavy beauty smoothing, HDR polish and studio perfection work against that look.

- Stop polishing the still once gains turn small and say so. The moving version usually decides whether the result feels real, so endless still revisions burn time and quota for little gain.

## Animate with restraint

- Animate the approved anchor with `media.generate_single_video` rather than starting from text alone when likeness or clothing must stay consistent.

- Keep the camera fixed and the movement small and in place. Turns, walking, large gestures and fast hand movement force the model to reinvent the face, hair, hands and clothing, and that is where the fake look shows first.

- Repeat the locked facts in every Muse media take prompt, covering the person, clothing, setting, framing, aspect ratio and light. Do not assume a later take inherits them from an earlier prompt, and see the external-service section below for services where the anchor image already carries those facts.

- Offer a closer crop as a realism lever and name its trade-off in the same breath. A knees-up or head-and-shoulders frame shows more face detail and less of the body, so let the user choose what to give up.

- Agree the number of takes before generating several, because each take can count against a rolling video quota. Generate the agreed takes with small deliberate variations, then let the user pick the best before any finishing work.

- Treat second-by-second choreography and beat timestamps as an untested refinement until one take proves them. Test them on a single take before spending quota on a batch built around them.

- Finish the chosen take with light sharpening, contrast and fine grain when a phone capture feel is wanted. Say that upscaling and grain mask smoothness and add no real detail that was never generated.

## Check before sending

- Inspect the result yourself before presenting it, at full size where possible. Look first at hands and fingers, hair consistency from frame to frame, feet meeting the floor, clothing edges, and skin that reads as smoothed render rather than skin.

- Check light coherence before adding skin detail. Face reflections and catchlights must point back to a light source the scene actually has, and uniform glossy shine across the face reads as render even when pores are present, so fix the single most fake light mismatch before changing anything else.

- Check every mirror and reflective surface against the real subject. The reflection must match pose, face, clothing, accessories and what the counter or room holds, and a mismatch there is a defect to name, not a detail to hope the user misses.

- Check that the scene obeys its own claims, such as a shallow depth of field actually blurring the background or a claimed full-length reflection actually showing the full body.

- Inspect a generated video by extracting frames across its full length before calling it natural. Measure blink duration, gaze movement, breathing and shoulder motion, hair movement, camera drift evenness, light movement, skin smoothing toward the end, and any watermark, since these are the tells a user spots first and a still-frame check misses.

- Run the inspect, revise and re-inspect loop yourself when your own check finds a fixable flaw. Listing flaws and handing the result over for the user to order the fix is unfinished work, so revise from your flaw list within the agreed take budget and check again before delivery.

- Name any flaw that still remains after that loop, in plain terms, instead of calling the result checked or passed. When the user asks whether it can get more realistic, give a real judgement and the cost of each next lever instead of praise.

- Frame a full-body shot so the person fills the frame and head to feet stay inside it, and name the trade-off that a distant full body makes the face small. Check hair volume conservation when hair is tied up, symmetric clothing edges and sock or sleeve heights, accessories that were never requested, and fingers and toes at full size.

- Warn the user before turning a supplied image into an avatar that the avatar is regenerated rather than cropped from the original, so likeness can drift badly. Prefer a head-and-shoulders photorealistic framing and avoid selfie arms or legs filling the foreground.

## Build reusable person and place assets

- Make a four-view sheet a candidate asset, not a locked one, until every panel passes. All panels must share face width, hair volume, outfit, footwear and accessory count and side, and the back panel is where a duplicated accessory hides, so inspect it at full size.

- Fix one panel defect with an edit that names only that panel and detail, then recheck the other panels for movement. Call the sheet locked only when face shape and skin texture also match the anchor, because a sheet with a narrower face or smoother skin locks in the drift it was meant to stop.

- Pair the person asset with a small set of fixed place angles when scenes keep drifting. Lock a few room viewpoints with their furniture and light, choose the angle and camera position before generating each shot, and simplify a heavy three-dimensional set into fixed angle stills when stills carry the same consistency for less work. Write worn-in clothing into candid assets, since newly bought clothing in every shot reads as generated.

## Hold consistency across a multi-shot series

- Write a locked spec before generating a series, covering face and makeup, hair and every accessory with its count, style, side and colour, the outfit down to trim width, sleeve length and fastenings, footwear and its decorations, recurring props, and the persona and expression range for this project. Reuse that wording verbatim in every shot prompt and change only the shot action and framing, because small colour and sleeve details are the ones that drift between shots.

- Treat crop variants of one look, such as full body, half body and headshot, as a series with the same lock. Changing the crop must not change the outfit, and each crop needs its own proportion check because a wider crop can thicken arms, widen shoulders or alter leg shape even when the face stays right.

- Scope persona and styling rules to the project they were set for. A rule agreed for one series or character does not automatically govern a different scene or format, so confirm which rules carry over instead of applying the last project's spec everywhere.

- Compare each finished shot side by side with the anchor and with neighbouring shots, zoomed in, before delivery. Presence is not a match, so check exact trim width and style, accessory count, style, side and position, prop design and size, lip and makeup finish, and outfit construction, not just whether each item appears somewhere.

- Check action logic as strictly as appearance. A bite leaves a mark, liquid comes from a visible source, hands touch what they claim to hold, gaze and expression match the moment, and a blade or tool points in a safe and plausible direction.

- Treat any shot with writing or readable text as high risk and check it character by character. Gaze belongs on the pen tip or page rather than the camera, the grip and paper orientation must suit the script, characters must run in the right order and not upside down, and a stiff expression fails the shot even when the text is right.

- Replace the shot concept after two failed takes on the same high-risk action instead of ordering a third identical attempt. Swap writing for holding the finished piece, route the shot to a model proven stronger on text, or composite the text in post, and say which route you took.

- Compare the whole finished set together, first shot against last, before calling it a set. Per-shot checks miss drift that only shows across the set, such as a shoe decoration changing colour or sleeves shortening in the closing frame.

- Edit only the named detail when the user wants to keep a frame and change one thing in it. Regenerating the whole shot to fix a shoe or accessory risks losing the frame they approved, so change that detail, then verify nothing else moved.

- Audit the whole batch against the current spec before delivering it, and re-audit earlier shots whenever the spec changes mid-series. A new rule invalidates shots made under the old one until they are checked again.

- Regenerate failing shots yourself and deliver only shots that pass the full checklist, using the inspect and revise loop above for any shot that cannot pass. Never claim a check that was only a glance at the overall effect.

- Keep the best previous version to revert to. Stacking new restrictions on every retry makes results stiffer, thinner and more plastic, so when a revision degrades overall, go back to the best version before changing anything else.

## Handle blocks and quota

- Explain a generation block as the media tool refusing the combination, not as the user's device failing and not as a certain rule. Name the elements that likely stacked up, and mark that reading as an inference when the tool gives no reason.

- Remember that a still passing review does not promise the video will pass. Motion, framing and camera position can change how the same outfit and scene are judged.

- Do not resubmit an identical blocked combination expecting a different result, and do not reword a request to slip past the check. Offer the closest workable alternative instead, label it as an alternative, and keep the original request acknowledged rather than quietly replaced.

- Separate quota from review when a generation fails. When a rolling video quota is exhausted, say the reset timing is unknown unless the tool states it, and do not promise that a paid plan changes video limits or review without evidence.

- Preserve the anchor still and the finished prompt when quota stops the work, so the job resumes from the approved frame instead of starting over. Tell the user exactly what is saved and what will happen when generation is possible again.

## Benchmark against a reference creator

- Compare frame by frame before generating again when the user names a reference video or creator. Extract frames at a fixed rate from the current take and study the reference for blink timing, gaze movement, head and shoulder motion, camera drift, light behaviour, skin texture over time and expression changes.

- Write natural quick blinks of roughly 0.1 to 0.4 seconds, occasional gaze wandering, and a look-down-then-up beat. Never write "slow blink" in a prompt, because the model follows it literally and the result reads as slow motion.

- Keep takes around 10 seconds when skin texture matters, since longer image-to-video takes progressively smooth the skin and freeze hair and shoulders. Prefer the standard model over a fast variant when micro-expression quality is the point, and check which model is actually selected before generating.

- Choose flaws selectively instead of maximising them. Keep the makeup, styling and attractiveness the user approved, then add only the imperfections that sell a real capture, such as pores, flyaway hair, uneven light and slight shine, without adding tired or unflattering defects the reference does not have.

- Report the gap honestly, covering what the reference does that the current take does not, the cause, and the exact fix for the next take. Match the benchmark first, then add what it lacks, such as a fixed persona, voice or series continuity.

## Reverse-engineer a reference video

- Measure hard data first with tools such as ffprobe and ffmpeg, covering real aspect ratio, exact duration, one take or cuts, a timestamped frame grid, and audio tempo and beat peaks. Do not reverse-engineer from semantic impressions alone.

- Rewrite abstract words such as premium, gorgeous or smooth as executable parameters for camera, light, facial features, motion rhythm and capture texture.

- Read coordinates from keyframes with a 10 percent grid overlay, record subject position and share of frame, and state fixed camera and no digital zoom when the reference holds still.

- Describe motion in physiological order, from eyeballs and eyelids to head, neck and shoulders, then hair and clothing hem. Write real flaws into the prompt, such as grain, motion smear, uneven blinking and shadow direction.

- Check the first frame for stickers, watermarks and mid-blink waste frames before animating it.

- Split templates by shot type. Close-up selfie shots get long prompts detailing micro-expression and texture, while full-body dance, multi-shot and outfit-change shots get short prompts that leave weight to limb motion and cut rhythm.

- Treat reported tool limits from teardowns as claims to verify before relying on them. One teardown reported about 10 seconds per take at most, native output up to 720p at 24 frames per second, no way to pass the original song in, possible rejection of reference filenames with Chinese characters, and easy deformation from violent motion, so segment longer work and align music in post.

- Expect poor fits, and say so before spending generations, for long dialogue in a language the tool handles badly, complex group dance over about 20 seconds, a big mirror combined with complex hand close-ups, and native 4K60 commercial delivery.

## Spend external generation credits deliberately

- Check the account balance, the cost of one take, the selected model, resolution, duration and watermark state before clicking generate on an external video service. Defaults can be a low-resolution sample mode or a fast model, and a free tier can leave a watermark that makes the take unpublishable.

- Surface the trade-off before spending when the remaining credits cover only one take or the result will carry a watermark. Let the user choose between a test take, waiting for free credits to refresh, and paying, and never buy a membership or credits without their approval.

- Prompt an external image-to-video service mainly for motion, camera and micro-expression when the anchor still already fixes appearance, and avoid redescribing the person at length. Treat this as a working rule to confirm from the result, since services differ in how much prompt detail helps.

- Report the actual cost and remaining balance after generation, taken from the service rather than estimated, so the next decision starts from real numbers.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Edit the user's own or licensed footage when the wanted scene cannot be generated. Cutting, colour, music and grain finishing on real footage keeps a realism no generation step has to invent.

- Reduce the scene before reducing the quality. One person, one room, one fixed camera and one simple action usually looks more real than a richer scene the model cannot hold together.
