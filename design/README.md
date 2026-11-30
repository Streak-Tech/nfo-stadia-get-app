# Link preview image

`assets/og-app.jpg` (1200x630) is the WhatsApp / social preview. Source: `og-image.html`.

Re-render from this folder's parent:

    "/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new --enable-unsafe-swiftshader \
      --hide-scrollbars --force-device-scale-factor=1 --window-size=1200,630 \
      --screenshot=og.png "file://$PWD/design/og-image.html#20"
    sips -s format jpeg -s formatOptions 88 og.png --out assets/og-app.jpg

`#20` is the shader time (backdrop frame). `og-phone.png` is the Play Store slide
`01-practice-like-it-s-exam-day.png` from nfo-stadia-mobile/marketing/out/android.
