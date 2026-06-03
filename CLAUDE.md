# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This is a **Mac-only AppleScript tool** that automates checking for available delivery slots on Amazon Fresh and Whole Foods (amazon.com checkout). It runs in Safari using JavaScript from Apple Events to interact with the page.

## Running the Script

This project has no build step or package manager. The runnable artifact is `delivery-window-finder.scpt` (compiled AppleScript binary). The `.applescript` file is the human-readable source.

To run: open `delivery-window-finder.scpt` in Script Editor on macOS and click Play. It cannot be run from the terminal in this repo.

To edit and test: modify `delivery-window-finder.applescript`, then compile it in Script Editor (File > Export as Script) to update the `.scpt` binary.

## Architecture

The script is a single-file AppleScript with no dependencies or modules. Its flow:

1. **Setup prompts** — walks the user through: OOS handling preference, confirming Safari JavaScript access is enabled, optional SMS notifications via Messages.app, and service selection (Whole Foods vs Amazon Fresh).
2. **Search loop** — opens a minimized Safari window, repeatedly loads the delivery slot page URL (`slot_site_url`), reads the page text, and branches on keyword matches:
   - Contains `"No delivery windows available"` → close tab, wait ~10s, retry
   - Contains OOS keyword → either auto-click continue and call `restartCheckout()`, or pause for user
   - Contains `"Schedule your order"` + `"AM"`/`"PM"` → slot found: notify via system notification + `say` + optional iMessage text
   - Unknown page → call `restartCheckout()`
3. **`restartCheckout()`** — navigates back to the cart URL, clicks through checkout flow buttons by class name/ID, and lands back at the slot page. This is used as a recovery mechanism for both unknown pages and post-OOS hangs.

## Key Constants

| Variable | Value | Purpose |
|---|---|---|
| `slot_site_url` | amazon.com checkout URL | Page loaded each polling cycle |
| `wfm_cart_url` | amazon.com/cart/localmarket | Whole Foods cart for checkout restart |
| `fresh_cart_url` | amazon.com/cart/fresh | Amazon Fresh cart for checkout restart |
| `no_slot_keyword` | "No delivery windows available" | Detects no-slot state |
| `oos_keyword` | "We're sorry we are unable to fulfill..." | Detects out-of-stock page |
| `slot_page_keyword` | "Schedule your order" | Detects slot page |

## Compatibility

Only works on macOS with Safari. Requires "Allow JavaScript from Apple Events" enabled in Safari's Develop menu. Only compatible with amazon.com checkout pages (not primenow.amazon.com). Page structure varies by region — designed for a New Jersey-region checkout layout.
