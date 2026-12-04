<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">
  <title>Opening website...</title>
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; }

    html, body {
      height: 100%;
      overflow: hidden;
      background: #ffffff;
    }

    body {
      display: flex;
      flex-direction: column;
      align-items: center;
      font-family: system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
      color: #333;
    }

    /* Social bar (top) */
    .social {
      width: 100%;
      display: flex;
      justify-content: center;
      flex-shrink: 0;
    }

    /* 300x250 ad slots (top and bottom) */
    .ad-big {
      width: 300px;
      height: 250px;
      display: flex;
      justify-content: center;
      align-items: center;
      flex-shrink: 0;
    }

    /* Middle area: loader first, then buttons */
    .main {
      flex: 1;
      width: 100%;
      min-height: 0;
      display: flex;
      flex-direction: column;
      align-items: center;
    }

    .loader {
      flex: 1;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: 14px;
    }

    .spinner {
      width: 44px;
      height: 44px;
      border: 4px solid #e6e6e6;
      border-top-color: #3b82f6;
      border-radius: 50%;
      animation: spin 0.9s linear infinite;
    }

    @keyframes spin { to { transform: rotate(360deg); } }

    .loader-text {
      font-size: 15px;
      letter-spacing: 0.3px;
      color: #555;
    }

    .dots::after {
      content: "";
      animation: dots 1.4s steps(4, end) infinite;
    }

    @keyframes dots {
      0%   { content: ""; }
      25%  { content: "."; }
      50%  { content: ".."; }
      75%  { content: "..."; }
    }

    .after {
      display: none;
      flex: 1;
      width: 100%;
      flex-direction: column;
      align-items: center;
      min-height: 0;
    }

    /* Button group: Surprise sits directly above Torrent */
    .btn-group {
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 22px;
    }

    /* Torrent button: large 3D */
    .torrent-btn {
      display: inline-block;
      font-size: 20px;
      font-weight: 700;
      color: #fff;
      text-decoration: none;
      padding: 16px 44px;
      border-radius: 18px;
      background: linear-gradient(180deg, #4fa3ff 0%, #1f6fe0 100%);
      box-shadow:
        inset 0 2px 0 rgba(255, 255, 255, 0.35),
        0 7px 0 #134aa3,
        0 12px 18px rgba(31, 111, 224, 0.35);
      transition: transform 0.08s, box-shadow 0.08s;
      white-space: nowrap;
    }

    .torrent-btn:active {
      transform: translateY(5px);
      box-shadow:
        inset 0 2px 0 rgba(255, 255, 255, 0.35),
        0 2px 0 #134aa3,
        0 4px 8px rgba(31, 111, 224, 0.3);
    }

    /* Surprise button: 70% of torrent size, color cycling fast */
    .surprise-btn {
      display: inline-block;
      font-size: 14px;
      font-weight: 700;
      color: #fff;
      text-decoration: none;
      padding: 11px 31px;
      border-radius: 13px;
      background: linear-gradient(180deg, #ff5e62 0%, #ff9966 100%);
      box-shadow:
        inset 0 2px 0 rgba(255, 255, 255, 0.35),
        0 5px 0 #b33a2a,
        0 9px 14px rgba(255, 94, 98, 0.35);
      animation: hueCycle 1.2s linear infinite;
      white-space: nowrap;
    }

    .surprise-btn:active {
      transform: translateY(4px);
      box-shadow:
        inset 0 2px 0 rgba(255, 255, 255, 0.35),
        0 1px 0 #b33a2a;
    }

    @keyframes hueCycle {
      from { filter: hue-rotate(0deg); }
      to   { filter: hue-rotate(360deg); }
    }

    /* Small responsive banner at the bottom, shown after 5 seconds */
    .small-banner {
      display: none;
      width: 100%;
      min-height: 50px;
      justify-content: center;
      align-items: flex-end;
      flex-shrink: 0;
      padding-bottom: 4px;
    }

    /* State after 5 seconds */
    body.ready .loader,
    body.ready .ad-big { display: none; }
    body.ready .after { display: flex; }
    body.ready .small-banner { display: flex; }
  </style>
</head>
<body>

  <!-- Social bar (top) -->
  <div class="social">
    <script data-cfasync="false" src="https://bauval.org/14/c987f6e8e0163d47d19bf8c82f543b37"></script>
  </div>

  <!-- Top 300x250 banner (hidden after 5 seconds) -->
  <div class="ad-big">
    <script>
      atOptions = {
        'key' : '5cec14c94add1904dcd0b3b285ba5665',
        'format' : 'iframe',
        'height' : 250,
        'width' : 300,
        'params' : {}
      };
    </script>
    <script data-cfasync="false" src="https://bauval.org/22/5cec14c94add1904dcd0b3b285ba5665"></script>
  </div>

  <!-- Middle: loader, then buttons after 5 seconds -->
  <div class="main">
    <div class="loader">
      <div class="spinner"></div>
      <div class="loader-text">Opening website<span class="dots"></span></div>
    </div>

    <div class="after">
      <div style="flex: 1;"></div>

      <div class="btn-group">
        <!-- Surprise button: above Torrent -->
        <a class="surprise-btn" href="https://araplhn.org/4/55dbef7d4d7e35ed4258c0a4f2fcb40c">Surprise 🎁</a>

        <!-- Torrent button -->
        <a class="torrent-btn" href="https://webtor.io">Torrent Website</a>
      </div>

      <div style="flex: 1.2;"></div>
    </div>
  </div>

  <!-- Bottom 300x250 banner (hidden after 5 seconds) -->
  <div class="ad-big">
    <script>
      atOptions = {
        'key' : '5cec14c94add1904dcd0b3b285ba5665',
        'format' : 'iframe',
        'height' : 250,
        'width' : 300,
        'params' : {}
      };
    </script>
    <script data-cfasync="false" src="https://bauval.org/22/5cec14c94add1904dcd0b3b285ba5665"></script>
  </div>

  <!-- Small banner at the bottom, sized by device width (shown after 5 seconds) -->
  <div class="small-banner">
    <script>
      (function () {
        var w = window.innerWidth;
        var o;
        if (w < 768) {
          o = { key: '9e38c3648ee037023220854f9688f38d', height: 50, width: 320 };
        } else if (w < 1024) {
          o = { key: 'bad88327539ebf5507bf250b8c31d1a3', height: 60, width: 468 };
        } else {
          o = { key: '92e545010ecf0dcec775dce1ac3ad563', height: 90, width: 728 };
        }
        window.atOptions = {
          'key': o.key,
          'format': 'iframe',
          'height': o.height,
          'width': o.width,
          'params': {}
        };
        document.write('<script data-cfasync="false" src="https://bauval.org/22/' + o.key + '"><\/script>');
      })();
    </script>
  </div>

  <script>
    // Switch to the ready state after exactly 5 seconds
    setTimeout(function () {
      document.body.classList.add('ready');
    }, 5000);
  </script>

</body>
</html>