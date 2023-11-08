## Why isn't VIA compatible with the Adept out-of-the-box? Didn't you promise that?

**TLDR: Currently, the Adept is not compatible with VIA. But, you can still use VIA with the Adept! Read on to find out more.**

When we released the Adept, we promised that it would function with VIA out-of-the-box. This is not currently true, and we're very sorry about it.

The reason why this happened is that the Adept definition has not yet been accepted into the QMK repository. The Adept definition has to be accepted before it will function with VIA out-of-the-box. We opened a request to have the Adept definition added into the QMK repository on September 12th, a full two weeks before we released the Adept. As of the time of this writing (November 8th), it's been almost two full months, and the request still hasn't been accepted.

[You can see our request to have the Adept definition added to the QMK repository here](https://github.com/qmk/qmk_firmware/pull/21989).

So, that's why VIA doesn't work out of the box. We're waiting, but in the meantime, there is a solution.

## The Solution

You can still use VIA with the Adept, and it'll only take a minute to set it up. It doesn't require downloading anything, or any kind of complicated setup. It's very easy!

### Step 1: Create a `via.json` file on your computer for the Adept

Create a new text file called `via.json`. Copy and paste the following contents into it:

```
{
  "name": "Ploopy Adept Trackball",
  "vendorId": "0x5043",
  "productId": "0x5C47",
  "customKeycodes": [
    {"name": "DPI Config", "title": "DPI Config", "shortName": "DPI"},
    {"name": "Drag Scroll", "title": "Drag Scroll", "shortName": "DragScl"}
  ],
  "matrix": {"rows": 1, "cols": 6},
  "layouts": {
    "keymap": [
      [
        {
          "h": 2
        },
        "0,1",
        {
          "x": 0.25,
          "h": 1.25
        },
        "0,2",
        {
          "x": 0.25,
          "h": 1.25
        },
        "0,3",
        {
          "x": 0.25,
          "h": 2
        },
        "0,4"
      ],
      [
        {
          "y": 1.25,
          "w": 1.75,
          "h": 2
        },
        "0,0",
        {
          "x": 1.25,
          "w": 1.75,
          "h": 2
        },
        "0,5"
      ]
    ]
  }
}
```

When you're done, save it.

### Step 2: Enable the Design Tab on the VIA app

Open the VIA app, either by going to [the online VIA app](https://usevia.app) or by opening the app on your computer (either works; it makes no difference which you use).

If using the online app, make sure that you use a browser that has WebHID enabled. I use Microsoft Edge for this.

Go to the `Settings` tab at the top of the screen, and enable the `Show Design tab` switch.

When you enable that switch, you should see a new tab appear at the top of the screen that looks like a paintbrush. If you hover over it, it should say `Design`.

### Step 3: Load the Adept `via.json` file that you just created

Click on the `Design` tab.

Click on the `Load` button, and upload the `via.json` file that you created in Step 1.

When it's finished loading, you should immediately see a visual representation of the Adept.

### Step 4: Done!

If you haven't already, plug in your Adept. It should work right away, and you can now customize your Adept with the VIA app!
