---
layout: doc
title: Combine saved workflows
---

# Combine saved workflows

AI can combine steps you have already tested separately. For example, run a saved “Set order filter” workflow, then a “Collect orders” workflow.

This is an advanced option. A single small task can usually be described in one request and saved as one workflow.

## Describe the order

Open a page suitable for both workflows and say in **Compile with AI**:

> Run “Set order filter” first, then run “Collect orders”.

Replace the example names with the actual saved names in **Workbench**. Answer AI questions carefully if names are similar.

Run the new workflow on a small sample. Check its output in Storage and open **Logs** to confirm that both parts ran. If the second part needs results from the first, explain that relationship and verify it in the output.

If a workflow needs [run parameters](/en/automation/start-stop#run-parameters), tell AI where its values should come from. For example, say, “Ask me for the order status when the combined workflow starts and pass it to ‘Set order filter’.” Test with a value you can easily check in the results.

## Editing and moving combined workflows

Changing a referenced workflow can change the combined task, so test it again. Before deleting a workflow, check whether other workflows or scheduled tasks use it.

On the combined workflow card, use **More actions → Download workflow (JSON)**. The current format includes its referenced workflows. Import that one package in the new browser to keep the calls connected. Restore the files, datasets, and service settings it needs separately, then run a small test. If the extension reports a missing workflow or an older reference, ask the author to repair the call and export a fresh package. [Back up and move workflows](/en/advanced/import-export)

To schedule an existing workflow directly, choose it in **New task → Workflow**. See [Scheduled tasks](/en/automation/scheduled-task).
