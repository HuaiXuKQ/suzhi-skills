# Virtual Character Series Production

## Tear down reference creators completely

- Cover the whole production system when the user shares reference creators, not just the visuals. Report persona and world, lead and supporting cast and what each one does, dialogue and who speaks, voice and dubbing, episode structure and hook, shot rhythm and cuts, music and subtitles, duration and resolution, and likely cost per episode.

- Separate what you actually saw from what a login wall, cover image or profile page could not show. Name the unseen parts, such as in-video dialogue, voice, subtitles, cuts and ending hook, as unverified, and say what access would settle them instead of filling gaps from the thumbnail.

- Turn the teardown into an original plan in the same reply. Keep the mechanics that work, such as supporting characters with real dialogue and a repeatable world, and change the setting, cast, gags and story beats so the series is recognisably its own rather than a copy.

- Apply a method learned from a shared link or tutorial to the current project in the same turn, and say where it changed the plan. Storing a technique without using it leaves the user to teach the same lesson again.

## Plan the episode before generating

- Present the full plan for one decision from the user, covering episode length, shot list with duration per shot, script, cast and supporting roles, voice approach, first frames, generation tool, draft pass, finishing steps and cost. Do not make the user supply missing pieces one at a time.

- Check script length against runtime with real numbers. Estimate spoken time from dialogue length at a natural pace, add action and reaction beats, and flag a script that is far too short or long for the target duration before any generation.

- Give supporting characters a function across the episode, such as welcoming, asking for help, guiding, reporting a problem and closing with a hook, with lines the lead answers. A lead alone in a rich world reads as unfinished next to reference series with a cast.

- Design for platform review from the script stage, covering outfit coverage, prop realism, dialogue, captions, cover text and AI generated labelling. Fixing these in the spec is cheaper than regenerating finished shots.

- Generate first frames for approval before spending video credits. Lock the specs and check every frame with [Photorealistic People Media](~/workspace/custom-skills/photorealistic_people_media/SKILL.md).

## Price the episode honestly

- Build the cost from the actual shot list, multiplying shots by duration and the credit rate at the chosen model and resolution, then add a retake allowance based on how often similar shots have failed. Present the estimate as an estimate and name the assumptions.

- Compare generation tools on the factors that decide this episode, such as longest take, dialogue and lip sync, character reference support, resolution, watermark and cost per finished second. Verify prices and limits on the tool itself before recommending where the user should pay.

- Offer a low resolution draft pass over the full episode when the tool supports it, priced separately from the final pass. A cheap full run catches story, dialogue timing and consistency problems before final quality credits are spent.

- Get approval for the episode spend as one number before generating, then follow the external credit checks in [Photorealistic People Media](~/workspace/custom-skills/photorealistic_people_media/SKILL.md) for each take.

## Produce and review in batches

- Generate in small batches so a drifted spec is caught before it spreads across the episode. Check each batch with [Photorealistic People Media](~/workspace/custom-skills/photorealistic_people_media/SKILL.md) before moving on.

- Review the assembled episode for dialogue timing, voice consistency, cut rhythm, subtitle accuracy and the closing hook, not only for single shot quality. A series lives or dies on whether the whole episode holds attention.

- Record what each episode taught, such as which prompts drifted, which shots needed retakes and what they cost, and fold it into the next episode plan. Repeat failures mean the lesson was stored but never applied.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Pilot one short episode or one scene at final quality before committing to a full length series. A finished pilot proves persona, voice, cost and audience response with far less spend.

- Reuse a proven world, cast and shot grammar across episodes and vary the story. Series recognition comes from repetition with one new element at a time, not from reinventing the format each episode.
