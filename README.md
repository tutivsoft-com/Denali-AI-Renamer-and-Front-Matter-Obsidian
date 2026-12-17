# Denali AI Renamer

Rename Markdown notes from their content with the existing automatic or optional review workflow.

## Release 5.0.78

Preserves useful rename error details without repeating reports for the same failure. Local build and tests passed. [Published on GitHub](https://github.com/tutivsoft-com/Denali-AI-Renamer-and-Front-Matter-Obsidian/releases/tag/5.0.78) and confirmed in Obsidian Community on 4 December 2026.

## Use

Enable Denali in Obsidian Community plugins and connect your account in settings. Open a Markdown note and run **Open renaming options for current note** to request a suggestion and review the destination. Denali uses the note body even when you select text in the editor. Edit the suggestion and choose **Rename**, or choose **Cancel** to leave the note unchanged.

**Rename current note** applies changes directly unless review is enabled. Turn on **Review before applying** before running a folder or multi-selection rename if you want to approve or skip each suggestion. **Show last rename result** summarizes the operation. **Undo last rename** restores the latest successful rename in this session. It does not reverse a whole batch or refund credits.

In 5.0.78, automatic renaming on creation only starts for filenames matching an **Untitled keywords** prefix, even with **Only rename untitled notes** off. See the [offline checks and screenshots](docs/ui-verification/2026-12-17-5.0.78/README.md).

## Account and billing

Connect your Constance account in plugin settings. If you create an account, confirm the email link and then connect again. Authentication, current offers, free allowance, purchased balance and payment confirmation use the Constance v2 service at https://app.tutivsoft.com.

Current paid names, descriptions, prices, currencies and included units come from the payment provider through Constance. Refresh the displayed offers before buying. If current pricing cannot be verified, buying is unavailable. Only canonical payment fulfillment grants credits. A completed purchase stays saved until the refreshed balance is saved and acknowledged. Pending requests retain their original identity after a retry or restart. Account and Buy credits use separate theme-aware sections with standard Obsidian controls. Balance summaries stay with Account. Purchase progress and elapsed time appear directly below the offers. Automatic checks begin after three seconds, then every five seconds for up to five minutes. Check payment and Cancel current purchase are the only purchase-status actions. Completion requires canonical fulfillment, a saved refreshed balance and acknowledgement of the original purchase. A browser return or timer does not grant credits.

New purchases use Paddle and USD. Existing historical purchases retain their original provider. No payment credentials are bundled in the plugin.

## Privacy and recovery

Account requests send authentication and billing information to Constance. Passwords are not saved. Session credentials and recovery state are kept in local plugin settings. Billing requests do not contain note or image contents. Requested AI actions send the selected input directly to the existing AI service. Basic app usage events use the existing analytics service without note contents. The local diagnostic buffer is separate from automatic startup and plugin error reports sent to Datadog. Reports include the plugin version, platform, error details and recent action names. Credentials are redacted; details from a failed operation can include file paths or content.

Uncertain older billing records are retained and are never replayed as new v2 charges. Connect the original account and contact support if an earlier operation needs recovery.

## Earlier release 5.0.75

Improves rename review, eligibility, and undo. Skips stale reviewed renames. [Release on GitHub](https://github.com/tutivsoft-com/Denali-AI-Renamer-and-Front-Matter-Obsidian/releases/tag/5.0.75).

## Version 5.0.73

Fix rename links, filename validation, filtering, casing, and file logs.

Requires Obsidian 1.5.0 or later. [GitHub releases](https://github.com/tutivsoft-com/Denali-AI-Renamer-and-Front-Matter-Obsidian/releases).

## Support

Choose **Open Help** in settings or run **Open documentation**. For a billing problem, retain the original purchase or operation identity and use the account portal. Do not share passwords or session tokens.
