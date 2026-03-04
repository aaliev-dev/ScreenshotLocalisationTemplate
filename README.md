This JSON is a localization-ready template for App Store screenshots.

At the top level, it has one key: appstore. Inside appstore, each key is a locale code (for example en-US, fr-FR, ar-SA, etc.). Each locale object contains the same set of screenshot entries: screenshot_01 through screenshot_06.

Each screenshot_0X object contains:

title: an object with "$type": "string" and "$value": "".

description_1, description_2, description_3: same structure as title ("$type": "string", "$value": "").

"$value" is where the actual localized text goes. In this template it is intentionally empty ("") to act as a “fill-in” prompt structure. The "$type": "string" wrapper is consistent across all fields and should remain unchanged.

The structure is meant to enforce consistency:

Same screenshot keys across all locales.

Same field set (title, description_1..3) per screenshot.

Values can contain escape sequences (like \n) and unicode escapes (like \u00A0) when needed.

