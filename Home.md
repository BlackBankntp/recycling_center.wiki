Welcome to the recycling_center wiki!
<!DOCTYPE html>
<html lang="th"><head>
<script data-gemini-client-app-runtime="true" data-bard-client-injected="true">(function() {
  // Rate limit: cap messages per 1000ms window to avoid freezing parent window on infinite log loops
  var MAX_MESSAGES_PER_SEC = 100;
  var windowStart = Date.now();
  var sentCount = 0;
  function postToParent(msg) {
    var now = Date.now();
    if (now - windowStart >= 1000) {
      windowStart = now;
      sentCount = 0;
    }
    if (sentCount >= MAX_MESSAGES_PER_SEC) {
      return;
    }
    sentCount++;
    window.parent.postMessage(msg, '*');
  }

  // 1. Console & Error Interception
  var originalConsoleLog = console.log;
  var originalConsoleWarn = console.warn;
  var originalConsoleError = console.error;

  function stringifyArg(arg) {
    if (arg instanceof Error) {
      return arg.message || String(arg);
    }
    if (typeof arg === 'object' && arg !== null) {
      try {
        return JSON.stringify(arg);
      } catch (e) {
        return '[Circular Object]';
      }
    }
    return String(arg);
  }

  function stringifyArgs(args) {
    var parts = [];
    for (var i = 0; i < args.length; i++) {
      parts.push(stringifyArg(args[i]));
    }
    return parts.join(' ');
  }

  function getErrorDetails(err) {
    if (err instanceof Error) {
      return {
        message: err.message || String(err),
        name: err.name || 'Error',
        stack: err.stack || null
      };
    }
    try {
      return {
        message: typeof err === 'string' ? err : JSON.stringify(err),
        name: 'UnknownErrorType',
        stack: null
      };
    } catch (e) {
      return {
        message: String(err),
        name: 'UnknownErrorType',
        stack: null
      };
    }
  }

  console.log = function() {
    var args = Array.prototype.slice.call(arguments);
    var message = stringifyArgs(args);
    postToParent({
      type: 'log',
      level: 'log',
      message: message,
      timestamp: Date.now()
    });
    if (originalConsoleLog) {
      originalConsoleLog.apply(console, args);
    }
  };

  console.warn = function() {
    var args = Array.prototype.slice.call(arguments);
    var message = stringifyArgs(args);
    postToParent({
      type: 'log',
      level: 'warn',
      message: message,
      timestamp: Date.now()
    });
    if (originalConsoleWarn) {
      originalConsoleWarn.apply(console, args);
    }
  };

  console.error = function() {
    var args = Array.prototype.slice.call(arguments);
    var errArg = null;
    for (var i = 0; i < args.length; i++) {
      if (args[i] instanceof Error || (args[i] && typeof args[i] === 'object' && 'stack' in args[i])) {
        errArg = args[i];
        break;
      }
    }
    var first = args[0];
    var details = getErrorDetails(errArg || first);
    var name = first instanceof Error ? getErrorDetails(first).name : 'ConsoleLoggedError';
    var message = args.length > 1 ? stringifyArgs(args) : details.message;
    postToParent({
      type: 'error',
      source: 'CONSOLE_ERROR',
      message: message,
      name: name,
      stack: details.stack,
      timestamp: Date.now()
    });
    if (originalConsoleError) {
      originalConsoleError.apply(console, args);
    }
  };

  window.addEventListener('error', function(event) {
    var details = event.error ? getErrorDetails(event.error) : {
      message: event.message || 'Script error',
      name: 'GlobalError',
      stack: null
    };
    postToParent({
      type: 'error',
      source: 'global',
      message: details.message,
      name: details.name,
      stack: details.stack,
      timestamp: Date.now()
    });
  });

  window.addEventListener('unhandledrejection', function(event) {
    var details = getErrorDetails(event.reason);
    postToParent({
      type: 'error',
      source: 'unhandledrejection',
      message: details.message || 'Unhandled Promise Rejection',
      name: details.name || 'UnhandledRejection',
      stack: details.stack,
      timestamp: Date.now()
    });
  });

  // 2. Prevent Scroll Chaining
(function() {
  if (window.__GEMINI_SCROLL_CHAINING_GUARD_INSTALLED__) {
    return;
  }
  window.__GEMINI_SCROLL_CHAINING_GUARD_INSTALLED__ = true;

  var SCROLL_KEYS = {
    'ArrowUp': 1, 'ArrowDown': 1, 'ArrowLeft': 1, 'ArrowRight': 1,
    ' ': 1, 'Spacebar': 1, 'PageUp': 1, 'PageDown': 1, 'Home': 1, 'End': 1
  };
  var HORIZONTAL_KEYS = { 'ArrowLeft': 1, 'ArrowRight': 1 };
  var SPACE_KEYS = { ' ': 1, 'Spacebar': 1 };
  var INTERACTIVE_SPACE_SELECTOR =
    "button, a, summary, [role='button'], [role='checkbox'], [role='tab'], [role='switch'], [role='menuitem'], [role='option'], [role='radio'], [role='slider']";

  function isTextEntryTarget(target) {
    if (!target) return false;
    var tagName = target.tagName;
    return tagName === 'INPUT' || tagName === 'TEXTAREA' ||
      tagName === 'SELECT' || target.isContentEditable === true;
  }

  function isInteractiveSpaceTarget(target) {
    if (!target) return false;
    var tagName = target.tagName;
    if (tagName === 'BUTTON' || tagName === 'A' || tagName === 'SUMMARY') {
      return true;
    }
    return typeof target.closest === 'function' && Boolean(target.closest(INTERACTIVE_SPACE_SELECTOR));
  }

  function canScroll(node, horizontal) {
    var overflows = horizontal ? node.scrollWidth > node.clientWidth
                               : node.scrollHeight > node.clientHeight;
    if (!overflows) return false;
    var style = window.getComputedStyle(node);
    var overflow = horizontal ? style.overflowX : style.overflowY;
    return overflow === 'auto' || overflow === 'scroll';
  }

  function hasScrollableAncestor(target, horizontal) {
    var node = target;
    while (node && node !== document.documentElement) {
      if (canScroll(node, horizontal)) return true;
      node = node.parentElement;
    }
    return false;
  }

  function rootCanScroll(horizontal) {
    var scroller = document.scrollingElement || document.documentElement;
    if (!scroller) return false;
    return horizontal ? scroller.scrollWidth > window.innerWidth + 1
                      : scroller.scrollHeight > window.innerHeight + 1;
  }

  window.addEventListener('keydown', function(event) {
    if (!SCROLL_KEYS[event.key]) return;
    if (event.defaultPrevented) return;
    if (event.altKey || event.metaKey || event.ctrlKey) return;
    if (isTextEntryTarget(event.target)) return;
    if (SPACE_KEYS[event.key] && isInteractiveSpaceTarget(event.target)) return;

    var horizontal = !!HORIZONTAL_KEYS[event.key];
    if (rootCanScroll(horizontal)) return;
    if (hasScrollableAncestor(event.target, horizontal)) return;

    event.preventDefault();
  }, { passive: false });
})();
})();</script>
<script data-bard-client-injected="true">(function() {
  if (typeof document === 'undefined' || typeof window === 'undefined') {
    return;
  }
  var SCHEME_RE = /^[a-zA-Z][a-zA-Z0-9+.-]*:/;
  var PROTOCOL_RELATIVE_RE = /^\/\/[^/\s\\]/;

  function postBlocked(href) {
    if (window.parent && window.parent !== window) {
      window.parent.postMessage(
        {
          type: 'blockedRelativeNavigation',
          href: typeof href === 'string' ? href.slice(0, 200) : ''
        },
        '*'
      );
    }
  }

  function parseHttpUrl(raw) {
    try {
      var parsed = new URL(raw);
      if (parsed.protocol === 'http:' || parsed.protocol === 'https:') {
        return parsed;
      }
    } catch (err) {}
    return null;
  }

  // SafeContentFrame runs on protocol 'blob:' with origin 'https://<hash>.scf.usercontent.goog'
  // (or on 'https:' under unsafeDocumentWrite), so compare origin regardless of loc.protocol.
  function isSameSandboxOriginHttpUrl(parsed) {
    var loc = window.location;
    return Boolean(loc && loc.origin && loc.origin !== 'null' && parsed.origin === loc.origin);
  }

  function isSameDocumentHashUrl(parsed) {
    var loc = window.location;
    if (!loc || !parsed.hash) {
      return false;
    }
    return (
      parsed.protocol === loc.protocol &&
      parsed.origin === loc.origin &&
      parsed.pathname === loc.pathname &&
      parsed.search === loc.search
    );
  }

  // Action-less forms and href="" resolve to the current blob: URL (plus a query string for GET),
  // which cannot be re-fetched and lands on an error page instead of reloading the preview.
  function isCurrentBlobDocumentUrl(parsed) {
    var loc = window.location;
    if (!loc || loc.protocol !== 'blob:' || parsed.protocol !== 'blob:') {
      return false;
    }
    var currentHref = typeof loc.href === 'string' ? loc.href : '';
    return parsed.href.split(/[?#]/)[0] === currentHref.split(/[?#]/)[0];
  }

  function getExternalBaseUrl() {
    var baseEl = document.querySelector('base[href]');
    if (!baseEl) {
      return null;
    }
    var rawBase = (baseEl.getAttribute('href') || '').trim();
    if (!rawBase) {
      return null;
    }
    var candidate = PROTOCOL_RELATIVE_RE.test(rawBase) ? 'https:' + rawBase : rawBase;
    var parsed = parseHttpUrl(candidate);
    if (!parsed || isSameSandboxOriginHttpUrl(parsed)) {
      return null;
    }
    return parsed;
  }

  function getTargetElement(target) {
    if (!target) {
      return null;
    }
    return target.nodeType === 1 ? target : target.parentElement || null;
  }

  function isPrimaryUnmodifiedClick(event) {
    return (
      (typeof event.button !== 'number' || event.button === 0) &&
      !event.metaKey &&
      !event.ctrlKey &&
      !event.shiftKey &&
      !event.altKey
    );
  }

  function openExternalUrl(url) {
    if (typeof window.open === 'function') {
      window.open(url, '_blank', 'noopener,noreferrer');
    }
  }

  function handleExternalOrSameOriginHttp(event, rawHref, parsed, targetAttr, forceOpenInNewTab) {
    if (isSameDocumentHashUrl(parsed)) {
      return;
    }
    if (isSameSandboxOriginHttpUrl(parsed)) {
      event.preventDefault();
      postBlocked(rawHref);
      return;
    }
    if ((forceOpenInNewTab || targetAttr !== '_blank') && isPrimaryUnmodifiedClick(event)) {
      event.preventDefault();
      openExternalUrl(parsed.href);
    }
  }

  // Bubble phase on window so guest SPA routers and document click listeners that call
  // event.preventDefault() run before this fallback intercepts the navigation.
  window.addEventListener('click', function(event) {
    if (event.defaultPrevented) {
      return;
    }
    var element = getTargetElement(event.target);
    if (!element || typeof element.closest !== 'function') {
      return;
    }
    var anchor = element.closest('a[href], area[href]');
    if (!anchor || anchor.hasAttribute('download')) {
      return;
    }
    var rawHref = (anchor.getAttribute('href') || '').trim();
    // Empty href="" is a cross-document navigation to the current document (or <base href>), so it
    // falls through to the external-base / blocked handling below instead of returning early.
    if (rawHref.charAt(0) === '#') {
      return;
    }
    var targetAttr = (anchor.getAttribute('target') || '').trim().toLowerCase();
    var isBlob = Boolean(window.location && window.location.protocol === 'blob:');

    if (PROTOCOL_RELATIVE_RE.test(rawHref)) {
      var protoUrl = parseHttpUrl('https:' + rawHref);
      if (protoUrl) {
        handleExternalOrSameOriginHttp(event, rawHref, protoUrl, targetAttr, isBlob);
      }
      return;
    }

    if (SCHEME_RE.test(rawHref)) {
      var scheme = rawHref.slice(0, rawHref.indexOf(':') + 1).toLowerCase();
      if (scheme === 'file:') {
        event.preventDefault();
        postBlocked(rawHref);
        return;
      }
      if (scheme !== 'http:' && scheme !== 'https:') {
        return;
      }
      var httpUrl = parseHttpUrl(rawHref);
      if (httpUrl) {
        handleExternalOrSameOriginHttp(event, rawHref, httpUrl, targetAttr, false);
      }
      return;
    }

    var externalBase = getExternalBaseUrl();
    if (externalBase) {
      try {
        var resolvedExternal = new URL(rawHref, externalBase.href);
        if (resolvedExternal.protocol === 'http:' || resolvedExternal.protocol === 'https:') {
          if (targetAttr !== '_blank' && isPrimaryUnmodifiedClick(event)) {
            event.preventDefault();
            openExternalUrl(resolvedExternal.href);
          }
          return;
        }
      } catch (err) {}
    }

    event.preventDefault();
    postBlocked(rawHref);
  });

  // Bubble-phase submit fallback so relative/same-origin/actionless <form> submissions are blocked
  // on browsers without Navigation API and on target="_blank" forms while preserving SPA onSubmit
  // handlers that call event.preventDefault() and in-document method="dialog" forms.
  window.addEventListener('submit', function(event) {
    if (event.defaultPrevented) {
      return;
    }
    var element = getTargetElement(event.target);
    if (!element) {
      return;
    }
    var form =
      element.tagName && element.tagName.toUpperCase() === 'FORM'
        ? element
        : typeof element.closest === 'function'
          ? element.closest('form')
          : null;
    if (!form || typeof form.getAttribute !== 'function') {
      return;
    }
    var submitter = event.submitter;
    var hasSubmitterMethod = Boolean(
      submitter && typeof submitter.hasAttribute === 'function' && submitter.hasAttribute('formmethod')
    );
    var method = (
      (hasSubmitterMethod ? submitter.getAttribute('formmethod') : form.getAttribute('method')) || ''
    )
      .trim()
      .toLowerCase();
    if (method === 'dialog') {
      return;
    }
    var hasSubmitterAction = Boolean(
      submitter && typeof submitter.hasAttribute === 'function' && submitter.hasAttribute('formaction')
    );
    var rawAction = (
      (hasSubmitterAction ? submitter.getAttribute('formaction') : form.getAttribute('action')) || ''
    ).trim();

    if (PROTOCOL_RELATIVE_RE.test(rawAction)) {
      var protoActionUrl = parseHttpUrl('https:' + rawAction);
      if (protoActionUrl && isSameSandboxOriginHttpUrl(protoActionUrl)) {
        event.preventDefault();
        postBlocked(rawAction);
      }
      return;
    }

    if (SCHEME_RE.test(rawAction)) {
      var actionScheme = rawAction.slice(0, rawAction.indexOf(':') + 1).toLowerCase();
      if (actionScheme === 'file:') {
        event.preventDefault();
        postBlocked(rawAction);
        return;
      }
      if (actionScheme !== 'http:' && actionScheme !== 'https:') {
        return;
      }
      var httpActionUrl = parseHttpUrl(rawAction);
      if (httpActionUrl && isSameSandboxOriginHttpUrl(httpActionUrl)) {
        event.preventDefault();
        postBlocked(rawAction);
      }
      return;
    }

    var externalBase = getExternalBaseUrl();
    if (externalBase) {
      try {
        var resolvedAction = new URL(rawAction, externalBase.href);
        if (
          (resolvedAction.protocol === 'http:' || resolvedAction.protocol === 'https:') &&
          !isSameSandboxOriginHttpUrl(resolvedAction)
        ) {
          return;
        }
      } catch (err) {}
    }

    event.preventDefault();
    postBlocked(rawAction);
  });

  // Defense-in-depth for cross-document relative navigations that bypass click/submit (for example
  // programmatic form.submit() or clicks whose propagation was stopped without preventDefault).
  if (window.navigation && typeof window.navigation.addEventListener === 'function') {
    window.navigation.addEventListener('navigate', function(event) {
      if (
        event.defaultPrevented ||
        !event.cancelable ||
        event.hashChange ||
        event.downloadRequest ||
        event.navigationType === 'reload'
      ) {
        return;
      }
      var dest = event.destination;
      if (!dest || dest.sameDocument) {
        return;
      }
      var destUrl = typeof dest.url === 'string' ? dest.url.trim() : '';
      var isBlockedDest = false;
      if (!destUrl || destUrl === 'about:blank' || destUrl === 'about:blank#blocked') {
        isBlockedDest = true;
      } else {
        try {
          var parsedDest = new URL(destUrl);
          if (
            parsedDest.protocol === 'file:' ||
            ((parsedDest.protocol === 'http:' || parsedDest.protocol === 'https:') &&
              isSameSandboxOriginHttpUrl(parsedDest)) ||
            isCurrentBlobDocumentUrl(parsedDest)
          ) {
            isBlockedDest = true;
          }
        } catch (err) {
          isBlockedDest = true;
        }
      }
      if (!isBlockedDest) {
        return;
      }
      event.preventDefault();
      var sourceEl = event.sourceElement;
      var reportedHref = '';
      if (sourceEl && typeof sourceEl.getAttribute === 'function') {
        reportedHref = (
          sourceEl.getAttribute('formaction') ||
          sourceEl.getAttribute('href') ||
          sourceEl.getAttribute('action') ||
          ''
        ).trim();
        if (!reportedHref && sourceEl.form && typeof sourceEl.form.getAttribute === 'function') {
          reportedHref = (sourceEl.form.getAttribute('action') || '').trim();
        }
      }
      if (
        !reportedHref &&
        destUrl &&
        destUrl.charAt(0) !== ':' &&
        destUrl.indexOf('blob:') !== 0 &&
        destUrl !== 'about:blank' &&
        destUrl !== 'about:blank#blocked'
      ) {
        reportedHref = destUrl;
      }
      postBlocked(reportedHref);
    });
  }
})();</script>
<script data-bard-client-injected="true" data-gemini-inline-edit="true">(function() {
  if (typeof document === 'undefined' || typeof window === 'undefined') {
    return;
  }
  document.addEventListener('input', function(event) {
    var target = event.target;
    if (
      target &&
      (target.isContentEditable === true ||
        (typeof target.hasAttribute === 'function' && target.hasAttribute('contenteditable')))
    ) {
      if (!document.documentElement) {
        return;
      }
      var clonedDoc = document.cloneNode(true);
      var injectedScripts = clonedDoc.querySelectorAll('[data-bard-client-injected="true"]');
      for (var i = 0; i < injectedScripts.length; i++) {
        if (injectedScripts[i].parentNode) {
          injectedScripts[i].parentNode.removeChild(injectedScripts[i]);
        }
      }
      window.parent.postMessage(
        {
          type: 'inlineEdit',
          html: '<!DOCTYPE html>\n' + clonedDoc.documentElement.outerHTML
        },
        '*'
      );
    }
  });
})();</script>
<script data-bard-client-injected="true">(function() {
  if (typeof document === 'undefined' || typeof window === 'undefined') {
    return;
  }
  var OVERLAY_SELECTOR =
    'dialog[open], [role="dialog"], [role="alertdialog"], [role="menu"], [role="listbox"], [role="combobox"][aria-expanded="true"]';

  function isVisibleOverlay(element) {
    if (element.closest('[hidden], [aria-hidden="true"], [inert]')) {
      return false;
    }
    if (window.getComputedStyle(element).visibility === 'hidden') {
      return false;
    }
    for (var cur = element; cur; cur = cur.parentElement) {
      if (window.getComputedStyle(cur).display === 'none') {
        return false;
      }
    }
    return true;
  }

  function hasOpenOverlay() {
    var candidates = document.querySelectorAll(OVERLAY_SELECTOR);
    for (var i = 0; i < candidates.length; i++) {
      if (isVisibleOverlay(candidates[i])) {
        return true;
      }
    }
    try {
      if (document.querySelector('[popover]:popover-open')) {
        return true;
      }
    } catch (err) {}
    return false;
  }

  function isNonEmptySearchInput(target) {
    return Boolean(target) &&
      target.tagName === 'INPUT' &&
      typeof target.type === 'string' &&
      target.type.toLowerCase() === 'search' &&
      typeof target.value === 'string' &&
      target.value.length > 0;
  }

  function hasTextSelection() {
    var selection = typeof window.getSelection === 'function' ? window.getSelection() : null;
    return Boolean(selection) && !selection.isCollapsed && String(selection.toString()).trim().length > 0;
  }

  function isPlainEscape(event) {
    return event.key === 'Escape' &&
      !event.altKey && !event.ctrlKey && !event.metaKey && !event.shiftKey &&
      !event.isComposing && !event.repeat && event.keyCode !== 229;
  }

  var blockedOnCapture = false;
  window.addEventListener('keydown', function(event) {
    if (event.key === 'Escape') {
      blockedOnCapture =
        hasOpenOverlay() || isNonEmptySearchInput(event.target) || hasTextSelection();
    }
  }, { capture: true });

  window.addEventListener('keydown', function(event) {
    if (!isPlainEscape(event) || event.defaultPrevented || blockedOnCapture) {
      return;
    }
    setTimeout(function() {
      if (event.defaultPrevented) {
        return;
      }
      if (window.parent && window.parent !== window) {
        window.parent.postMessage({ type: 'escapeKey' }, '*');
      }
    }, 0);
  });
})();</script>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
  <title>ระบบแผนที่ 3 มิติ — ศูนย์วิจัยและพัฒนาเทคโนโลยีรีไซเคิล (กพร.)</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin="">
  <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+Thai:wght@300;400;500;600;700&amp;family=JetBrains+Mono:wght@400;600&amp;display=swap" rel="stylesheet">
  <style>
    /* =========================================================================
       DESIGN TOKENS & BASE RESET
       ========================================================================= */
    :root {
      --bg-panel: rgba(15, 23, 42, 0.86);
      --bg-card: rgba(30, 41, 59, 0.92);
      --border: rgba(148, 163, 184, 0.24);
      --text-main: #f8fafc;
      --text-muted: #94a3b8;
      --accent: #38bdf8;
      --accent-2: #10b981;
      --warn: #f59e0b;
      --danger: #ef4444;
      --radius: 14px;
      --shadow: 0 12px 32px rgba(2, 6, 23, 0.48);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html, body {
      width: 100%;
      height: 100%;
      overflow: hidden;
      font-family: 'Noto Sans Thai', system-ui, -apple-system, sans-serif;
      background: #0f172a;
      color: var(--text-main);
      user-select: none;
      -webkit-tap-highlight-color: transparent;
    }

    #canvas-container {
      position: fixed;
      inset: 0;
      width: 100vw;
      height: 100vh;
      touch-action: none;
    }

    #canvas-container canvas {
      display: block;
      width: 100% !important;
      height: 100% !important;
    }

    /* ---------- 3D Projected Labels Layer ---------- */
    #labels-layer {
      position: fixed;
      inset: 0;
      pointer-events: none;
      z-index: 8;
      overflow: hidden;
    }

    .map-label {
      position: absolute;
      transform: translate(-50%, -100%);
      padding: 4px 8px;
      border-radius: 8px;
      background: rgba(15, 23, 42, 0.84);
      backdrop-filter: blur(6px);
      border: 1px solid rgba(255, 255, 255, 0.22);
      color: #f8fafc;
      font-size: 11px;
      font-weight: 600;
      white-space: nowrap;
      box-shadow: 0 4px 14px rgba(0, 0, 0, 0.35);
      pointer-events: auto;
      cursor: pointer;
      display: flex;
      align-items: center;
      gap: 5px;
      transition: transform 0.15s ease, border-color 0.15s ease;
    }

    .map-label:hover {
      border-color: var(--accent);
      transform: translate(-50%, -108%) scale(1.06);
      z-index: 20;
    }

    .map-label .dot {
      width: 8px;
      height: 8px;
      border-radius: 50%;
      flex-shrink: 0;
      border: 1px solid rgba(255, 255, 255, 0.7);
    }

    .map-label::after {
      content: '';
      position: absolute;
      left: 50%;
      bottom: -5px;
      transform: translateX(-50%);
      border-left: 5px solid transparent;
      border-right: 5px solid transparent;
      border-top: 5px solid rgba(15, 23, 42, 0.84);
    }

    /* ---------- Top Header Bar ---------- */
    .top-bar {
      position: fixed;
      top: 12px;
      left: 12px;
      right: 12px;
      z-index: 25;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      pointer-events: none;
    }

    .brand-card {
      pointer-events: auto;
      display: flex;
      align-items: center;
      gap: 11px;
      padding: 9px 14px;
      background: var(--bg-panel);
      backdrop-filter: blur(14px);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      box-shadow: var(--shadow);
      flex-shrink: 0;
    }

    .brand-icon {
      width: 36px;
      height: 36px;
      border-radius: 10px;
      background: linear-gradient(135deg, #0ea5e9, #10b981);
      display: grid;
      place-items: center;
      font-size: 19px;
      flex-shrink: 0;
    }

    .brand-title {
      font-size: 14px;
      font-weight: 700;
      line-height: 1.25;
    }

    .brand-sub {
      font-size: 11px;
      color: var(--text-muted);
      margin-top: 1px;
    }

    .toolbar {
      pointer-events: auto;
      display: flex;
      align-items: center;
      gap: 5px;
      padding: 6px;
      background: var(--bg-panel);
      backdrop-filter: blur(14px);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      box-shadow: var(--shadow);
      overflow-x: auto;
      scrollbar-width: none;
      max-width: 100%;
    }

    .toolbar::-webkit-scrollbar {
      display: none;
    }

    .toolbar-sep {
      width: 1px;
      height: 22px;
      background: var(--border);
      margin: 0 2px;
      flex-shrink: 0;
    }

    .btn {
      border: 1px solid transparent;
      background: rgba(51, 65, 85, 0.65);
      color: var(--text-main);
      font-family: inherit;
      font-size: 12px;
      font-weight: 500;
      padding: 7px 10px;
      border-radius: 9px;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      gap: 5px;
      white-space: nowrap;
      flex-shrink: 0;
      transition: all 0.16s ease;
    }

    .btn:hover {
      background: rgba(71, 85, 105, 0.9);
      border-color: rgba(148, 163, 184, 0.35);
    }

    .btn.active {
      background: rgba(14, 165, 233, 0.28);
      border-color: var(--accent);
      color: #bae6fd;
    }

    .btn-qa {
      background: rgba(16, 185, 129, 0.18);
      border-color: rgba(16, 185, 129, 0.55);
      color: #6ee7b7;
      font-weight: 600;
    }

    .btn-qa.has-error {
      background: rgba(239, 68, 68, 0.22);
      border-color: rgba(239, 68, 68, 0.65);
      color: #fca5a5;
    }

    .btn-share {
      background: rgba(56, 189, 248, 0.2);
      border-color: rgba(56, 189, 248, 0.55);
      color: #bae6fd;
      font-weight: 600;
    }

    .btn-share:hover {
      background: rgba(14, 165, 233, 0.35);
      border-color: #38bdf8;
    }

    /* ---------- Left Directory Sidebar ---------- */
    .sidebar {
      position: fixed;
      top: 78px;
      left: 12px;
      bottom: 12px;
      width: 292px;
      z-index: 20;
      background: var(--bg-panel);
      backdrop-filter: blur(14px);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      box-shadow: var(--shadow);
      display: flex;
      flex-direction: column;
      overflow: hidden;
      transition: transform 0.24s cubic-bezier(0.22, 1, 0.36, 1);
    }

    .sidebar.collapsed {
      transform: translateX(calc(-100% - 20px));
    }

    .sidebar-header {
      padding: 12px 12px 8px;
      border-bottom: 1px solid var(--border);
      display: flex;
      flex-direction: column;
      gap: 8px;
    }

    .sidebar-title-row {
      display: flex;
      align-items: center;
      justify-content: space-between;
      font-size: 13px;
      font-weight: 600;
    }

    .search-input {
      width: 100%;
      padding: 8px 11px;
      border-radius: 9px;
      border: 1px solid var(--border);
      background: rgba(15, 23, 42, 0.72);
      color: var(--text-main);
      font-family: inherit;
      font-size: 12.5px;
      outline: none;
      transition: border-color 0.16s ease;
    }

    .search-input:focus {
      border-color: var(--accent);
    }

    .filter-chips {
      display: flex;
      flex-wrap: wrap;
      gap: 5px;
    }

    .chip {
      padding: 4px 9px;
      border-radius: 999px;
      font-size: 11px;
      font-weight: 500;
      border: 1px solid var(--border);
      background: rgba(30, 41, 59, 0.65);
      color: var(--text-muted);
      cursor: pointer;
      transition: all 0.15s ease;
    }

    .chip.active, .chip:hover {
      background: rgba(56, 189, 248, 0.2);
      border-color: var(--accent);
      color: #e0f2fe;
    }

    .building-list {
      flex: 1;
      overflow-y: auto;
      padding: 8px;
      display: flex;
      flex-direction: column;
      gap: 6px;
    }

    .building-list::-webkit-scrollbar {
      width: 6px;
    }

    .building-list::-webkit-scrollbar-thumb {
      background: rgba(148, 163, 184, 0.28);
      border-radius: 99px;
    }

    .b-item {
      display: flex;
      align-items: center;
      gap: 10px;
      padding: 8px 10px;
      border-radius: 10px;
      background: rgba(30, 41, 59, 0.6);
      border: 1px solid transparent;
      cursor: pointer;
      text-align: left;
      width: 100%;
      color: var(--text-main);
      font-family: inherit;
      transition: all 0.16s ease;
    }

    .b-item:hover {
      background: rgba(51, 65, 85, 0.78);
      border-color: rgba(148, 163, 184, 0.25);
    }

    .b-item.selected {
      background: rgba(14, 165, 233, 0.2);
      border-color: var(--accent);
    }

    .b-swatch {
      width: 30px;
      height: 30px;
      border-radius: 8px;
      display: grid;
      place-items: center;
      font-family: 'JetBrains Mono', monospace;
      font-size: 10px;
      font-weight: 700;
      color: #fff;
      text-shadow: 0 1px 3px rgba(0, 0, 0, 0.65);
      flex-shrink: 0;
      border: 1px solid rgba(255, 255, 255, 0.28);
    }

    .b-meta {
      min-width: 0;
      flex: 1;
    }

    .b-name {
      font-size: 12.5px;
      font-weight: 600;
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }

    .b-sub {
      font-size: 11px;
      color: var(--text-muted);
      margin-top: 1px;
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }

    /* ---------- Info Card (Bottom-Right) ---------- */
    .info-card {
      position: fixed;
      right: 12px;
      bottom: 12px;
      width: min(350px, calc(100vw - 24px));
      z-index: 22;
      background: var(--bg-panel);
      backdrop-filter: blur(14px);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      box-shadow: var(--shadow);
      padding: 14px 16px;
      display: none;
      flex-direction: column;
      gap: 10px;
    }

    .info-card.visible {
      display: flex;
      animation: slideUp 0.2s ease;
    }

    @keyframes slideUp {
      from { opacity: 0; transform: translateY(10px); }
      to { opacity: 1; transform: translateY(0); }
    }

    .info-head {
      display: flex;
      align-items: flex-start;
      justify-content: space-between;
      gap: 10px;
    }

    .info-badge {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      font-family: 'JetBrains Mono', monospace;
      font-size: 11px;
      font-weight: 700;
      padding: 2px 8px;
      border-radius: 999px;
      color: #fff;
      text-shadow: 0 1px 2px rgba(0, 0, 0, 0.5);
    }

    .info-title {
      font-size: 15px;
      font-weight: 700;
      margin-top: 5px;
    }

    .info-th {
      font-size: 12px;
      color: var(--text-muted);
    }

    .info-close {
      background: rgba(51, 65, 85, 0.7);
      border: 1px solid var(--border);
      color: var(--text-main);
      width: 28px;
      height: 28px;
      border-radius: 8px;
      cursor: pointer;
      font-size: 14px;
      flex-shrink: 0;
    }

    .info-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 6px;
    }

    .info-stat {
      background: rgba(30, 41, 59, 0.75);
      border: 1px solid var(--border);
      border-radius: 9px;
      padding: 7px 8px;
      text-align: center;
    }

    .info-stat .val {
      font-family: 'JetBrains Mono', monospace;
      font-size: 12.5px;
      font-weight: 700;
      color: #e0f2fe;
    }

    .info-stat .lbl {
      font-size: 10px;
      color: var(--text-muted);
      margin-top: 1px;
    }

    .info-desc {
      font-size: 12px;
      line-height: 1.55;
      color: #e2e8f0;
    }

    /* ---------- Measure Status Pill ---------- */
    #measure-status {
      position: fixed;
      left: 50%;
      bottom: 18px;
      transform: translateX(-50%);
      z-index: 24;
      display: none;
      padding: 8px 16px;
      border-radius: 999px;
      background: rgba(15, 23, 42, 0.92);
      border: 1px solid var(--warn);
      color: #fde68a;
      font-size: 12.5px;
      box-shadow: var(--shadow);
      white-space: nowrap;
    }

    /* ---------- Scale / Legend Pill ---------- */
    .compass-badge {
      position: fixed;
      right: 14px;
      top: 78px;
      z-index: 14;
      background: var(--bg-panel);
      backdrop-filter: blur(10px);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 8px 11px;
      display: flex;
      align-items: center;
      gap: 10px;
      font-size: 11px;
      color: var(--text-muted);
      box-shadow: var(--shadow);
      pointer-events: none;
    }

    .compass-n {
      width: 24px;
      height: 24px;
      border-radius: 50%;
      border: 1px solid var(--border);
      display: grid;
      place-items: center;
      font-family: 'JetBrains Mono', monospace;
      font-weight: 700;
      color: #f87171;
      font-size: 11px;
      background: rgba(30, 41, 59, 0.7);
    }

    /* ---------- Modals (QA & Share/Deploy) ---------- */
    .modal-backdrop {
      position: fixed;
      inset: 0;
      z-index: 60;
      background: rgba(2, 6, 23, 0.72);
      backdrop-filter: blur(6px);
      display: none;
      align-items: center;
      justify-content: center;
      padding: 16px;
    }

    .modal-backdrop.open {
      display: flex;
    }

    .modal-box {
      width: min(760px, 100%);
      max-height: 88vh;
      background: #0f172a;
      border: 1px solid var(--border);
      border-radius: 16px;
      box-shadow: 0 24px 60px rgba(0, 0, 0, 0.65);
      display: flex;
      flex-direction: column;
      overflow: hidden;
    }

    .modal-head {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 14px 18px;
      border-bottom: 1px solid var(--border);
      font-weight: 700;
      font-size: 15px;
    }

    .modal-tabs {
      display: flex;
      gap: 6px;
      padding: 10px 18px 0;
      border-bottom: 1px solid var(--border);
    }

    .tab-btn {
      background: transparent;
      border: none;
      border-bottom: 2px solid transparent;
      color: var(--text-muted);
      font-family: inherit;
      font-size: 12.5px;
      font-weight: 600;
      padding: 8px 12px;
      cursor: pointer;
    }

    .tab-btn.active {
      color: var(--accent);
      border-bottom-color: var(--accent);
    }

    .modal-body {
      padding: 16px 18px;
      overflow-y: auto;
      display: flex;
      flex-direction: column;
      gap: 12px;
    }

    .qa-summary {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 8px;
    }

    .qa-box {
      background: rgba(30, 41, 59, 0.72);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 12px 10px;
      text-align: center;
    }

    .qa-num {
      font-family: 'JetBrains Mono', monospace;
      font-size: 24px;
      font-weight: 700;
      color: #6ee7b7;
    }

    .qa-num.err {
      color: #f87171;
    }

    .qa-lbl {
      font-size: 11px;
      color: var(--text-muted);
      margin-top: 2px;
    }

    pre.code-box {
      background: #020617;
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 12px;
      font-family: 'JetBrains Mono', monospace;
      font-size: 11.5px;
      line-height: 1.5;
      color: #cbd5e1;
      overflow-x: auto;
      max-height: 360px;
      user-select: text;
    }

    .step-card {
      background: rgba(30, 41, 59, 0.62);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 12px 14px;
      font-size: 12.5px;
      line-height: 1.55;
    }

    .step-card strong {
      color: #bae6fd;
    }

    .deploy-feedback {
      display: none;
      padding: 10px 12px;
      border-radius: 10px;
      border: 1px solid transparent;
      font-size: 12.5px;
      line-height: 1.5;
    }

    /* ---------- Error Banner ---------- */
    #error-banner {
      position: fixed;
      inset: 0;
      z-index: 99;
      background: rgba(15, 23, 42, 0.94);
      display: none;
      place-items: center;
      padding: 24px;
      text-align: center;
    }

    .error-inner {
      max-width: 480px;
      background: #1e293b;
      border: 1px solid rgba(239, 68, 68, 0.6);
      border-radius: 14px;
      padding: 22px;
    }

    /* ---------- Mobile / Tablet Responsiveness ---------- */
    @media (max-width: 767px) {
      .top-bar {
        flex-direction: column;
        align-items: stretch;
        gap: 6px;
        top: 8px;
        left: 8px;
        right: 8px;
      }

      .brand-card {
        padding: 7px 10px;
      }

      .brand-title {
        font-size: 13px;
      }

      .brand-sub {
        font-size: 10px;
      }

      .sidebar {
        top: 112px;
        left: 8px;
        bottom: 8px;
        width: min(285px, calc(100vw - 16px));
      }

      .compass-badge {
        display: none;
      }

      .qa-summary {
        grid-template-columns: repeat(2, 1fr);
      }

      .info-card {
        left: 8px;
        right: 8px;
        bottom: 8px;
        width: auto;
        padding: 12px;
      }
    }
  </style>
</head>
<body>
  <!-- 3D WebGL Canvas Mount -->
  <div id="canvas-container"></div>

  <!-- Projected 3D Building Labels Layer -->
  <div id="labels-layer" style="display: block;"></div>

  <!-- Top Header & Controls Toolbar -->
  <header class="top-bar">
    <div class="brand-card">
      <div class="brand-icon">♻️</div>
      <div>
        <div class="brand-title">ศูนย์วิจัยและพัฒนาเทคโนโลยีรีไซเคิล (กพร.)</div>
        <div class="brand-sub">ผัง 3 มิติสเกลจริง (~124 × 212 ม.) · อ้างอิงภาพโดรนและดาวเทียมจริง</div>
      </div>
    </div>

    <div class="toolbar">
      <button class="btn" id="btn-sidebar" title="เปิด/ปิดรายชื่ออาคาร">☰ รายชื่อ</button>
      <div class="toolbar-sep"></div>
      <button class="btn active" data-cam="iso">มุมโดรน (SE)</button>
      <button class="btn" data-cam="top">มุมสูง</button>
      <button class="btn" data-cam="east">ฝั่งแม่น้ำ</button>
      <button class="btn" data-cam="west">มุมทิศ NW</button>
      <div class="toolbar-sep"></div>
      <button class="btn" id="btn-time">☀️ กลางวัน</button>
      <button class="btn active" id="btn-labels">🏷️ ป้ายชื่อ</button>
      <button class="btn" id="btn-grid">▦ กริด 10ม.</button>
      <button class="btn" id="btn-measure">📏 วัดระยะ</button>
      <div class="toolbar-sep"></div>
      <button class="btn btn-qa" id="btn-qa">✅ QA เรขาคณิต: 0 ปัญหา</button>
      <button class="btn btn-share" id="btn-deploy">🌐 แชร์ / ส่งต่อ</button>
    </div>
  </header>

  <!-- Compass & Scale Indicator -->
  <div class="compass-badge">
    <div class="compass-n">N</div>
    <div>
      <div style="color:#f8fafc;font-weight:600;">1 หน่วย = 1 เมตร</div>
      <div>แม่น้ำอยู่ฝั่งตะวันออก (E)</div>
    </div>
  </div>

  <!-- Left Directory Sidebar -->
  <aside class="sidebar" id="sidebar">
    <div class="sidebar-header">
      <div class="sidebar-title-row">
        <span>📋 รายการอาคารและระบบ (14 จุด)</span>
        <button class="info-close" id="sidebar-close" title="ซ่อนแถบ">✕</button>
      </div>
      <input type="text" id="search-input" class="search-input" placeholder="ค้นหาชื่ออาคาร, รหัส (เช่น B7, WWT1)...">
      <div class="filter-chips" id="filter-chips">
        <button class="chip active" data-zone="all">ทั้งหมด</button>
        <button class="chip" data-zone="main">อาคารหลัก</button>
        <button class="chip" data-zone="utility">บำบัด/ควบคุมมลพิษ</button>
        <button class="chip" data-zone="west">ฝั่งตะวันตก</button>
      </div>
    </div>
    <div class="building-list" id="building-list"></div>
  </aside>

  <!-- Building Detail Info Card -->
  <section class="info-card" id="info-card">
    <div class="info-head">
      <div>
        <span class="info-badge" id="info-badge">B1</span>
        <div class="info-title" id="info-title">Laboratory Building</div>
        <div class="info-th" id="info-th">อาคารห้องปฏิบัติการ</div>
      </div>
      <button class="info-close" id="info-close" title="ปิด">✕</button>
    </div>
    <div class="info-grid">
      <div class="info-stat">
        <div class="val" id="info-size">30 × 40 ม.</div>
        <div class="lbl">กว้าง × ลึก</div>
      </div>
      <div class="info-stat">
        <div class="val" id="info-height">9.5 ม.</div>
        <div class="lbl">ความสูงโดยประมาณ</div>
      </div>
      <div class="info-stat">
        <div class="val" id="info-area">1,200 ตร.ม.</div>
        <div class="lbl">พื้นที่ฐาน</div>
      </div>
    </div>
    <div class="info-desc" id="info-desc"></div>
    <div style="display:flex;gap:8px;">
      <button class="btn active" id="info-focus" style="flex:1;justify-content:center;">🎯 บินกล้องไปยังจุดนี้</button>
    </div>
  </section>

  <!-- Measure Mode Status Bar -->
  <div id="measure-status" style="display: none;">โหมดวัดระยะ: คลิกจุดที่ 1 บนพื้น</div>

  <!-- QA Overlap Checker Modal -->
  <div class="modal-backdrop" id="qa-modal">
    <div class="modal-box">
      <div class="modal-head">
        <span>🛡️ ตรวจสอบเรขาคณิตอัตโนมัติ (OBB / SAT Overlap Checker)</span>
        <button class="info-close" id="qa-close">✕</button>
      </div>
      <div class="modal-tabs">
        <button class="tab-btn active" data-tab="report">รายงานตรวจสด</button>
        <button class="tab-btn" data-tab="script">สคริปต์ tools/check-map-overlaps.mjs</button>
      </div>
      <div class="modal-body">
        <div id="qa-tab-report" style="display:block;"></div>
        <div id="qa-tab-script" style="display:none;">
          <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:8px;gap:8px;">
            <span style="font-size:12px;color:var(--text-muted);">คัดลอกไปบันทึกเป็น <code>tools/check-map-overlaps.mjs</code> เพื่อรันด้วย Node.js</span>
            <button class="btn btn-share" id="btn-copy-script">📋 คัดลอกสคริปต์</button>
          </div>
          <pre class="code-box" id="qa-script-code"></pre>
        </div>
      </div>
    </div>
  </div>

  <!-- Share / Export Standalone HTML Modal -->
  <div class="modal-backdrop" id="deploy-modal">
    <div class="modal-box">
      <div class="modal-head">
        <span>🌐 แชร์ / ส่งต่อเว็บแอป 3 มิติ (สร้างลิงก์สาธารณะฟรี)</span>
        <button class="info-close" id="deploy-close">✕</button>
      </div>
      <div class="modal-body">
        <div class="step-card">
          ระบบแผนที่ 3 มิตินี้ถูกแพ็กอยู่ใน<strong>ไฟล์เดียว (`index.html`)</strong> พร้อมใช้งานทันทีโดยไม่ต้องตั้งค่า Server สามารถดาวน์โหลดหรือคัดลอกโค้ดไปอัปโหลดสร้างลิงก์ HTTPS ส่งให้คนอื่นเปิดดูบนคอมหรือมือถือได้ฟรีใน 1 นาที
        </div>
        <div style="display:flex;flex-wrap:wrap;gap:8px;">
          <button class="btn btn-share" id="btn-download-html" style="padding:10px 16px;font-size:13px;">⬇️ ดาวน์โหลดไฟล์ index.html</button>
          <button class="btn" id="btn-copy-full-html" style="padding:10px 16px;font-size:13px;">📋 คัดลอกโค้ด HTML ทั้งหมด</button>
        </div>
        <div class="deploy-feedback" id="deploy-feedback" style="display: none;"></div>
        <div class="step-card">
          <strong>วิธีเปิดลิงก์ออนไลน์ฟรี:</strong>
          <ol style="padding-left:20px;margin-top:6px;display:flex;flex-direction:column;gap:4px;">
            <li>นำไฟล์ <code>index.html</code> ไปวางไว้ในโฟลเดอร์ใหม่ 1 โฟลเดอร์</li>
            <li>เปิดเว็บไซต์ <code>app.netlify.com/drop</code> (Netlify Drop) หรือ <code>vercel.com/new</code> หรือ GitHub Pages</li>
            <li>ลากโฟลเดอร์วางเพื่อรับลิงก์ HTTPS จริง แล้วส่งให้ผู้อื่นเปิดดูได้ทันที</li>
          </ol>
        </div>
      </div>
    </div>
  </div>

  <!-- Runtime Error Fallback Overlay -->
  <div id="error-banner" style="display: none;">
    <div class="error-inner">
      <div style="font-size:28px;margin-bottom:8px;">⚠️</div>
      <div style="font-size:16px;font-weight:700;color:#fca5a5;margin-bottom:6px;">ไม่สามารถเปิดฉากแผนที่ 3 มิติได้</div>
      <div id="error-msg" style="font-size:12.5px;color:#cbd5e1;line-height:1.5;word-break:break-word;"></div>
      <div style="font-size:11.5px;color:#94a3b8;margin-top:12px;">กรุณาตรวจสอบการเชื่อมต่ออินเทอร์เน็ตสำหรับโหลด Three.js และรีเฟรชหน้าเว็บอีกครั้ง</div>
    </div>
  </div>

  <!-- Three.js Core r128 + OrbitControls -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/three@0.128.0/examples/js/controls/OrbitControls.js"></script>

  <script>
    (function () {
      'use strict';

      function showFatalError(msg) {
        const banner = document.getElementById('error-banner');
        const msgEl = document.getElementById('error-msg');
        if (msgEl) msgEl.textContent = msg;
        if (banner) banner.style.display = 'grid';
      }

      // Lightweight fallback orbit/pan/zoom controller if OrbitControls CDN is blocked
      function createFallbackOrbitControls(camera, domElement) {
        const target = new THREE.Vector3(2, 2, 10);
        const spherical = new THREE.Spherical();
        const offset = new THREE.Vector3();
        let isDragging = false;
        let mode = 'orbit';
        let lastX = 0, lastY = 0;

        function syncSphericalFromCamera() {
          offset.copy(camera.position).sub(target);
          spherical.setFromVector3(offset);
        }

        function applyCamera() {
          spherical.phi = Math.max(0.1, Math.min(Math.PI * 0.485, spherical.phi));
          spherical.radius = Math.max(18, Math.min(360, spherical.radius));
          offset.setFromSpherical(spherical);
          camera.position.copy(target).add(offset);
          camera.lookAt(target);
        }

        domElement.addEventListener('pointerdown', (e) => {
          isDragging = true;
          mode = (e.button === 2 || e.shiftKey) ? 'pan' : 'orbit';
          lastX = e.clientX;
          lastY = e.clientY;
        });

        window.addEventListener('pointermove', (e) => {
          if (!isDragging) return;
          const dx = e.clientX - lastX;
          const dy = e.clientY - lastY;
          lastX = e.clientX;
          lastY = e.clientY;
          syncSphericalFromCamera();
          if (mode === 'orbit') {
            spherical.theta -= dx * 0.006;
            spherical.phi -= dy * 0.006;
          } else {
            const panScale = spherical.radius * 0.0012;
            const right = new THREE.Vector3().subVectors(target, camera.position).cross(camera.up).normalize();
            const forward = new THREE.Vector3(Math.sin(spherical.theta), 0, Math.cos(spherical.theta));
            target.addScaledVector(right, -dx * panScale);
            target.addScaledVector(forward, -dy * panScale);
          }
          applyCamera();
        });

        window.addEventListener('pointerup', () => { isDragging = false; });
        domElement.addEventListener('contextmenu', (e) => e.preventDefault());
        domElement.addEventListener('wheel', (e) => {
          e.preventDefault();
          syncSphericalFromCamera();
          spherical.radius *= e.deltaY > 0 ? 1.09 : 0.92;
          applyCamera();
        }, { passive: false });

        return {
          target,
          enableDamping: false,
          dampingFactor: 0.07,
          maxPolarAngle: Math.PI * 0.485,
          minDistance: 18,
          maxDistance: 360,
          update() {
            camera.lookAt(target);
          },
        };
      }

      function initApp() {
        try {
          if (typeof THREE === 'undefined') {
            throw new Error('ไม่สามารถโหลดไลบรารี Three.js (three.min.js) จาก CDN ได้');
          }

          // =========================================================================
          // 1. MASTER LAYOUT DATA (1 unit = 1 meter | X: East(+), Z: South(+))
          // =========================================================================
          const MIN_ROAD_GAP = 0.3;

          const MAP_LAYOUT = {
            bounds: { minX: -52, maxX: 62, minZ: -104, maxZ: 104 },

            // Exact building footprints matching real dimensions & drone photos
            buildings: [
              {
                id: 'B1',
                name: 'Laboratory Building',
                thName: 'อาคารห้องปฏิบัติการ (B1)',
                zone: 'main',
                x: 30, z: -56, w: 30, d: 40, h: 8.6, rotY: 0,
                color: '#f2c4d8', roofColor: '#e8edf2',
                desc: 'อาคารห้องปฏิบัติการและสำนักงาน 2 ชั้นสีชมพูอ่อน ขนาดจริง 30 × 40 ม. แบ่ง 3 ช่วงเชื่อมติดกัน หลังคาเมทัลชีทสีขาวซ่อนในกระบังผนัง พร้อมกันสาดที่จอดรถฝั่งใต้ กันสาดทางเข้ากลาง ท่อดูดควันสแตนเลส และป้ายชื่อหน่วยงานริมแม่น้ำ',
                camOffset: [42, 26, 38],
              },
              {
                id: 'B2',
                name: 'Particle Separation Building',
                thName: 'อาคารคัดแยกอนุภาค (B2)',
                zone: 'main',
                x: 25.5, z: 6, w: 40, d: 40, h: 11.4, rotY: 0,
                color: '#3ea4db', roofColor: '#c2c8ce',
                desc: 'อาคารคัดแยกอนุภาค ขนาดจริง 40 × 40 ม. โครงสร้างหลังคาจั่วเมทัลชีทสีเทาอ่อน 3 ช่วงแนวตะวันออก-ตก ผนังล่างสีฟ้าคาดบนด้วยแผ่นลอนเมทัลชีทสีเทาเงินแนวนอน ลูกหมุนระบายอากาศ 15 ตัว ประตูม้วนรถบรรทุกฝั่งตะวันตก และแผงโซลาร์เซลล์ 12 แผงบนลาดหลังคาช่วงเหนือ',
                camOffset: [48, 30, 44],
              },
              {
                id: 'WWT1',
                name: 'Waste Water Treatment System (B2–B7)',
                thName: 'ระบบบำบัดน้ำเสียแบบเคมี (ระหว่าง B2–B7)',
                zone: 'utility',
                x: 28, z: 31.1, w: 30, d: 5.8, h: 6.8, rotY: 0,
                color: '#2563eb', roofColor: '#cbd5e1',
                desc: 'ระบบบำบัดน้ำเสียแบบเคมีใต้โครงเหล็กถักหลังคาจั่วเปิดโล่งสีขาวครีม (30 × 5.8 ม.) โดดเด่นด้วยถังเก็บน้ำเสียสีน้ำเงินขนาดใหญ่ด้านฝั่งแม่น้ำ พร้อมถังเคมีสีขาว เครื่องฟิวเตอร์เพรส ถังตกตะกอน ตู้ควบคุม และท่อเชื่อมเข้าอาคาร B7',
                camOffset: [20, 12, 22],
              },
              {
                id: 'B7',
                name: 'Hydrometallurgy Building',
                thName: 'อาคารโลหการสารละลาย (B7)',
                zone: 'main',
                x: 24.5, z: 44, w: 40, d: 15, h: 9.8, rotY: 0,
                color: '#73cf78', roofColor: '#484e52',
                desc: 'อาคารวิจัยโลหการสารละลาย (Hydrometallurgy) ขนาดจริง 40 × 15 ม. ผนังสีเขียวพาสเทลพร้อมปีกหลังคาลาดซ้าย-ขวาเอกลักษณ์ หลังคากระเบื้องลอนสีเทาเข้มคราบเก่าติดตั้งลูกหมุนระบายอากาศ เชื่อมต่อระบบ WWT1 ทางด้านเหนือ และ WWT2 ริมแม่น้ำด้านตะวันออก',
                camOffset: [44, 24, 34],
              },
              {
                id: 'WWT2',
                name: 'Waste Water Treatment System (East B7)',
                thName: 'ระบบบำบัดน้ำเสียและไอระเหย (ริมแม่น้ำหน้า B7)',
                zone: 'utility',
                x: 49.5, z: 45.4, w: 8.2, d: 16.8, h: 9.8, rotY: 0,
                color: '#0d9488', roofColor: '#e2e8f0',
                desc: 'ชุดบำบัดน้ำเสียและไอสารเคมีติดผนังสีเขียวด้านตะวันออกของ B7 ริมแม่น้ำ ภายในแนวเส้นเหลืองความปลอดภัย ประกอบด้วยถังสแตนเลสแนวตั้งคู่ทางทิศใต้ ตู้ชิลเลอร์พร้อมไฟสัญญาณ ชุดบำบัด 3 ชุด ท่อส่งขนาดใหญ่ 3 แนวออกจากผนัง B7 และปล่องสแตนเลสทรงสูง 3 ต้นปลายข้องอสีน้ำเงิน',
                camOffset: [22, 13, 20],
              },
              {
                id: 'B8',
                name: 'Pyrometallurgy Building',
                thName: 'อาคารโลหการความร้อน (B8)',
                zone: 'main',
                x: 24.5, z: 70, w: 40, d: 15, h: 9.8, rotY: 0,
                color: '#e6a395', roofColor: '#c0c7ce',
                desc: 'อาคารวิจัยโลหการความร้อนสูง (Pyrometallurgy) ขนาดจริง 40 × 15 ม. ผนังล่างสีส้มอมชมพูอ่อนคาดบนด้วยแผ่นลอนเมทัลชีทสีเทาเงินแนวนอน หลังคาจั่วเมทัลชีทสีเทาอ่อนพร้อมลูกหมุนระบายอากาศ เชื่อมต่อระบบ APC1 ริมแม่น้ำด้านตะวันออก',
                camOffset: [44, 24, 34],
              },
              {
                id: 'APC1',
                name: 'Air Pollution Control System (East B8)',
                thName: 'ระบบควบคุมมลพิษทางอากาศ (ริมแม่น้ำหน้า B8)',
                zone: 'utility',
                x: 49.5, z: 70, w: 8.2, d: 15.6, h: 11.8, rotY: 0,
                color: '#6366f1', roofColor: '#94a3b8',
                desc: 'ระบบควบคุมมลพิษทางอากาศติดผนังฝั่งตะวันออกของ B8 ริมแม่น้ำ ประกอบด้วยถังหล่อเย็น/หอฟอกทรงกลมสีขาวทางมุมเหนือ ชุดท่อสแตนเลสกลาง และตู้กรองฝุ่น Baghouse/Scrubber สีน้ำเงินเทาพร้อมท่อดักท์และปล่องระบายอากาศสูงทางทิศใต้',
                camOffset: [24, 14, 22],
              },
              {
                id: 'B9',
                name: 'North-West Main Warehouse',
                thName: 'อาคารคลังวัสดุและโรงเก็บฝั่งเหนือ (B9)',
                zone: 'west',
                x: -38, z: -60, w: 22, d: 54, h: 8.4, rotY: 0,
                color: '#8f887f', roofColor: '#4c5155',
                desc: 'อาคารโรงเก็บขนาดใหญ่ฝั่งตะวันตกเฉียงเหนือ แนวยาวเหนือ-ใต้ขนานถนนซอยสุขสมบูรณ์ หลังคาสีเทาเข้มคราบเก่า ใช้จัดเก็บวัตถุดิบและอุปกรณ์ภาคสนาม',
                camOffset: [-38, 36, 48],
              },
              {
                id: 'B10',
                name: 'North Central Storage',
                thName: 'อาคารเก็บพัสดุกลางตอนเหนือ (B10)',
                zone: 'west',
                x: -14.5, z: -63, w: 17, d: 32, h: 7.4, rotY: 0,
                color: '#cfc9be', roofColor: '#52565a',
                desc: 'อาคารคลังกลางตอนเหนือ ผนังปูนฉาบสีครีมเทา ตั้งอยู่ด้านตะวันออกของ B9 ใกล้ลานจอดรถ P2',
                camOffset: [-28, 28, 42],
              },
              {
                id: 'B11',
                name: 'Entrance Gate Support Building',
                thName: 'อาคารสนับสนุนใกล้ประตูทางเข้า (B11)',
                zone: 'west',
                x: -39, z: -23, w: 20, d: 14, h: 6.5, rotY: 0,
                color: '#d6d2c9', roofColor: '#505458',
                desc: 'อาคารฝั่งตะวันตกติดประตูทางเข้าซอยสุขสมบูรณ์ ใกล้ศาลเจ้าพ่อหนูและแนวถนนทางเข้าหลัก',
                camOffset: [-32, 22, 32],
              },
              {
                id: 'B3',
                name: 'West Workshop 1',
                thName: 'อาคารปฏิบัติการตะวันตก 1 (B3)',
                zone: 'west',
                x: -27.5, z: 11, w: 38, d: 16, h: 8.0, rotY: 0,
                color: '#e5e7eb', roofColor: '#484d52',
                desc: 'อาคารปฏิบัติการและคลังฝั่งตะวันตก แถวที่ 1 ผนังปูนขาวตัดเสาเทาเข้มและหน้าต่างบานเกล็ดยาว ตั้งอยู่ตรงข้ามอาคารคัดแยกอนุภาค (B2)',
                camOffset: [-38, 26, 36],
              },
              {
                id: 'B4',
                name: 'West Canopy Storage',
                thName: 'อาคารคลังหลังคาเชื่อมกลาง (B4)',
                zone: 'west',
                x: -27.5, z: 28.5, w: 36, d: 12, h: 6.2, rotY: 0,
                color: '#cbd5e1', roofColor: '#474c50',
                desc: 'อาคารเก็บพัสดุและลานทำงานใต้หลังคาลอนสีเทาเข้ม ตั้งอยู่ระหว่างอาคาร B3 และ B5',
                camOffset: [-36, 22, 32],
              },
              {
                id: 'B5',
                name: 'West Workshop 2',
                thName: 'อาคารปฏิบัติการตะวันตก 2 (B5)',
                zone: 'west',
                x: -27.5, z: 46, w: 38, d: 16, h: 8.0, rotY: 0,
                color: '#e2e5e9', roofColor: '#454a4f',
                desc: 'อาคารปฏิบัติการฝั่งตะวันตก แถวที่ 2 ผนังปูนขาวเก่าพร้อมหลังคาจั่วกระเบื้องลอนเข้ม อยู่ตรงข้ามอาคารโลหการสารละลาย (B7)',
                camOffset: [-38, 26, 36],
              },
              {
                id: 'B6',
                name: 'West Workshop 3',
                thName: 'อาคารปฏิบัติการตะวันตก 3 (B6)',
                zone: 'west',
                x: -27.5, z: 70, w: 38, d: 16, h: 7.8, rotY: 0,
                color: '#dcdad4', roofColor: '#484d52',
                desc: 'อาคารปฏิบัติการฝั่งตะวันตก แถวที่ 3 (ใต้สุด) อยู่ตรงข้ามอาคารโลหการความร้อน (B8)',
                camOffset: [-38, 26, 36],
              },
            ],

            roads: [
              { id: 'R1', name: 'ซอยสุขสมบูรณ์ (West Public Road)', x: -56, z: 0, w: 8, d: 216, rotY: 0, orient: 'v', public: true },
              { id: 'R2', name: 'ถนนทางเข้าหลัก (Entrance Road)', x: -28, z: -10, w: 48, d: 8, rotY: 0, orient: 'h', public: false },
              { id: 'R3', name: 'ถนนกลางโครงการ (Internal N-S Road)', x: -1, z: 18, w: 6, d: 164, rotY: 0, orient: 'v', public: false },
              { id: 'R4', name: 'ทางเดินบริการริมเขื่อน (East Riverbank Walkway)', x: 59, z: 0, w: 4.4, d: 212, rotY: 0, orient: 'v', public: false },
            ],

            pads: [
              { id: 'P1', name: 'ลานจอดรถกลาง (ระหว่าง B1–B2)', x: 25.5, z: -25, w: 42, d: 16, rotY: 0 },
              { id: 'P2', name: 'ลานจอดรถฝั่งตะวันตก (หน้า B10–B11)', x: -16, z: -30, w: 20, d: 26, rotY: 0 },
            ],
          };

          // =========================================================================
          // 2. OBB / SAT GEOMETRY OVERLAP & CLEARANCE AUDITOR
          // =========================================================================
          function getOBBCorners(box) {
            const hw = box.w / 2;
            const hd = box.d / 2;
            const c = Math.cos(box.rotY || 0);
            const s = Math.sin(box.rotY || 0);
            return [[-hw, -hd], [hw, -hd], [hw, hd], [-hw, hd]].map(([lx, lz]) => ({
              x: box.x + lx * c + lz * s,
              z: box.z - lx * s + lz * c,
            }));
          }

          function obbSignedGap(a, b) {
            const ca = getOBBCorners(a);
            const cb = getOBBCorners(b);
            const axes = [];
            for (const list of [ca, cb]) {
              for (let i = 0; i < 4; i++) {
                const p1 = list[i];
                const p2 = list[(i + 1) % 4];
                const ex = p2.x - p1.x;
                const ez = p2.z - p1.z;
                const len = Math.hypot(ex, ez) || 1;
                axes.push({ x: -ez / len, z: ex / len });
              }
            }
            let maxSep = -Infinity;
            for (const ax of axes) {
              let minA = Infinity, maxA = -Infinity;
              let minB = Infinity, maxB = -Infinity;
              for (const p of ca) {
                const v = p.x * ax.x + p.z * ax.z;
                if (v < minA) minA = v;
                if (v > maxA) maxA = v;
              }
              for (const p of cb) {
                const v = p.x * ax.x + p.z * ax.z;
                if (v < minB) minB = v;
                if (v > maxB) maxB = v;
              }
              const sep = Math.max(minB - maxA, minA - maxB);
              if (sep > maxSep) maxSep = sep;
            }
            return maxSep;
          }

          function runOverlapAudit() {
            const buildingOverlaps = [];
            const roadClearanceIssues = [];
            const padRoadOverlaps = [];
            let minRoadGap = Infinity;

            for (let i = 0; i < MAP_LAYOUT.buildings.length; i++) {
              for (let j = i + 1; j < MAP_LAYOUT.buildings.length; j++) {
                const a = MAP_LAYOUT.buildings[i];
                const b = MAP_LAYOUT.buildings[j];
                const gap = obbSignedGap(a, b);
                if (gap < -0.001) {
                  buildingOverlaps.push({ a: a.id, b: b.id, overlap: Math.abs(gap).toFixed(2) });
                }
              }
            }

            for (const b of MAP_LAYOUT.buildings) {
              for (const r of MAP_LAYOUT.roads) {
                const gap = obbSignedGap(b, r);
                if (gap < minRoadGap) minRoadGap = gap;
                if (gap < MIN_ROAD_GAP - 0.001) {
                  roadClearanceIssues.push({ building: b.id, road: r.id, gap: gap.toFixed(2) });
                }
              }
            }

            for (const p of MAP_LAYOUT.pads) {
              for (const r of MAP_LAYOUT.roads) {
                const gap = obbSignedGap(p, r);
                if (gap < -0.001) {
                  padRoadOverlaps.push({ pad: p.id, road: r.id, overlap: Math.abs(gap).toFixed(2) });
                }
              }
            }

            return {
              buildingOverlaps,
              roadClearanceIssues,
              padRoadOverlaps,
              minRoadGap: isFinite(minRoadGap) ? minRoadGap : 0,
              totalIssues: buildingOverlaps.length + roadClearanceIssues.length + padRoadOverlaps.length,
            };
          }

          const auditResult = runOverlapAudit();

          // =========================================================================
          // 3. THREE.JS SCENE, CAMERA, RENDERER & LIGHTING
          // =========================================================================
          const container = document.getElementById('canvas-container');
          const scene = new THREE.Scene();
          scene.background = new THREE.Color(0xcbdbe6);
          scene.fog = new THREE.Fog(0xcbdbe6, 185, 480);

          const camera = new THREE.PerspectiveCamera(44, window.innerWidth / window.innerHeight, 0.5, 950);
          camera.position.set(106, 48, 92);

          const renderer = new THREE.WebGLRenderer({ antialias: true, powerPreference: 'high-performance' });
          renderer.setSize(window.innerWidth, window.innerHeight);
          renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, 2));
          renderer.shadowMap.enabled = true;
          renderer.shadowMap.type = THREE.PCFSoftShadowMap;
          if ('outputEncoding' in renderer) renderer.outputEncoding = THREE.sRGBEncoding;
          container.appendChild(renderer.domElement);

          const controls = (typeof THREE.OrbitControls === 'function')
            ? new THREE.OrbitControls(camera, renderer.domElement)
            : createFallbackOrbitControls(camera, renderer.domElement);

          controls.target.set(20, 4, 16);
          controls.enableDamping = true;
          controls.dampingFactor = 0.07;
          controls.maxPolarAngle = Math.PI * 0.485;
          controls.minDistance = 16;
          controls.maxDistance = 380;
          controls.update();

          // Soft bright daylight matching Bangkok riverfront drone photography
          const hemiLight = new THREE.HemisphereLight(0xf3f7fa, 0x5c645a, 0.85);
          scene.add(hemiLight);

          const sunLight = new THREE.DirectionalLight(0xfffaf0, 1.38);
          sunLight.position.set(95, 130, 68);
          sunLight.castShadow = true;
          sunLight.shadow.mapSize.set(2048, 2048);
          sunLight.shadow.camera.near = 20;
          sunLight.shadow.camera.far = 430;
          const dCam = 145;
          sunLight.shadow.camera.left = -dCam;
          sunLight.shadow.camera.right = dCam;
          sunLight.shadow.camera.top = dCam;
          sunLight.shadow.camera.bottom = -dCam;
          sunLight.shadow.bias = -0.0005;
          scene.add(sunLight);

          // Procedural Canvas Textures (zero external dependencies)
          function makeCanvasTex(w, h, drawFn, repeatX = 1, repeatY = 1) {
            const c = document.createElement('canvas');
            c.width = w; c.height = h;
            drawFn(c.getContext('2d'), w, h);
            const tex = new THREE.CanvasTexture(c);
            tex.wrapS = THREE.RepeatWrapping;
            tex.wrapT = THREE.RepeatWrapping;
            tex.repeat.set(repeatX, repeatY);
            if ('sRGBEncoding' in THREE) tex.encoding = THREE.sRGBEncoding;
            return tex;
          }

          // Horizontal ribbed silver-grey cladding (B2 & B8 upper facades)
          const claddingTex = makeCanvasTex(256, 256, (ctx, w, h) => {
            ctx.fillStyle = '#adb5bd';
            ctx.fillRect(0, 0, w, h);
            for (let y = 0; y < h; y += 16) {
              ctx.fillStyle = '#cfd5db';
              ctx.fillRect(0, y, w, 5);
              ctx.fillStyle = '#7c858e';
              ctx.fillRect(0, y + 10, w, 5);
            }
            ctx.fillStyle = 'rgba(70,80,90,0.18)';
            for (let x = 0; x < w; x += 64) ctx.fillRect(x, 0, 2, h);
          }, 3, 1);

          // Light grey standing-seam metal sheet roof (B1, B2, B8, WWT1)
          const metalRoofTex = makeCanvasTex(256, 256, (ctx, w, h) => {
            ctx.fillStyle = '#bcc3c9';
            ctx.fillRect(0, 0, w, h);
            for (let x = 0; x < w; x += 18) {
              ctx.fillStyle = '#cfd5db';
              ctx.fillRect(x, 0, 3, h);
              ctx.fillStyle = '#9aa3ac';
              ctx.fillRect(x + 15, 0, 2, h);
            }
          }, 4, 2);

          // Weathered dark charcoal corrugated fiber-cement roof (B7 & West Warehouses)
          const weatheredRoofTex = makeCanvasTex(256, 256, (ctx, w, h) => {
            ctx.fillStyle = '#484d52';
            ctx.fillRect(0, 0, w, h);
            for (let x = 0; x < w; x += 10) {
              ctx.fillStyle = x % 20 === 0 ? 'rgba(255,255,255,0.06)' : 'rgba(0,0,0,0.16)';
              ctx.fillRect(x, 0, 4, h);
            }
            let ws = 771;
            const r = () => { ws = (ws * 16807) % 2147483647; return (ws - 1) / 2147483646; };
            for (let i = 0; i < 65; i++) {
              const px = r() * w, py = r() * h, pw = 6 + r() * 20, ph = 20 + r() * 70;
              ctx.fillStyle = r() > 0.45 ? 'rgba(20,24,26,0.22)' : 'rgba(130,136,140,0.13)';
              ctx.fillRect(px, py, pw, ph);
            }
          }, 4, 2);

          // Weathered concrete yard apron texture
          const apronConcreteTex = makeCanvasTex(256, 256, (ctx, w, h) => {
            ctx.fillStyle = '#9ea2a6';
            ctx.fillRect(0, 0, w, h);
            let cs = 991;
            const r = () => { cs = (cs * 16807) % 2147483647; return (cs - 1) / 2147483646; };
            for (let i = 0; i < 900; i++) {
              const px = r() * w, py = r() * h, rad = 2 + r() * 14;
              ctx.fillStyle = r() > 0.5 ? 'rgba(195,198,200,0.18)' : 'rgba(85,82,76,0.16)';
              ctx.beginPath(); ctx.arc(px, py, rad, 0, Math.PI * 2); ctx.fill();
            }
            ctx.strokeStyle = 'rgba(70,74,78,0.25)';
            ctx.lineWidth = 2;
            for (let x = 0; x < w; x += 64) { ctx.beginPath(); ctx.moveTo(x, 0); ctx.lineTo(x, h); ctx.stroke(); }
            for (let y = 0; y < h; y += 64) { ctx.beginPath(); ctx.moveTo(0, y); ctx.lineTo(w, y); ctx.stroke(); }
          }, 10, 18);

          // Riprap rocky riverbank edge texture
          const riprapTex = makeCanvasTex(128, 256, (ctx, w, h) => {
            ctx.fillStyle = '#535852';
            ctx.fillRect(0, 0, w, h);
            let rs = 313;
            const r = () => { rs = (rs * 16807) % 2147483647; return (rs - 1) / 2147483646; };
            for (let i = 0; i < 220; i++) {
              ctx.fillStyle = ['#6e7370', '#484d49', '#8a8e89', '#393d3a'][Math.floor(r() * 4)];
              ctx.beginPath(); ctx.ellipse(r() * w, r() * h, 5 + r() * 9, 4 + r() * 7, r() * Math.PI, 0, Math.PI * 2); ctx.fill();
            }
          }, 1, 14);

          // Shared Dynamic Materials
          const windowMat = new THREE.MeshStandardMaterial({
            color: 0x263340,
            emissive: 0xfef08a,
            emissiveIntensity: 0.06,
            roughness: 0.2,
            metalness: 0.65,
          });
          const lampBulbMat = new THREE.MeshStandardMaterial({
            color: 0xfff7ed,
            emissive: 0xfde68a,
            emissiveIntensity: 0.14,
            roughness: 0.2,
          });
          const steelMat = new THREE.MeshStandardMaterial({ color: 0xa2acb5, roughness: 0.36, metalness: 0.62 });
          const creamFrameMat = new THREE.MeshStandardMaterial({ color: 0xeae6d7, roughness: 0.5, metalness: 0.2 });
          const darkSteelMat = new THREE.MeshStandardMaterial({ color: 0x334155, roughness: 0.5, metalness: 0.62 });
          const yellowSafetyMat = new THREE.MeshStandardMaterial({ color: 0xfacc15, roughness: 0.45, metalness: 0.15 });
          const concreteMat = new THREE.MeshStandardMaterial({ color: 0xc2c6ca, roughness: 0.9, metalness: 0.05 });
          const claddingMat = new THREE.MeshStandardMaterial({ map: claddingTex, roughness: 0.42, metalness: 0.46 });
          const lightMetalRoofMat = new THREE.MeshStandardMaterial({ map: metalRoofTex, roughness: 0.44, metalness: 0.32 });
          const darkWeatheredRoofMat = new THREE.MeshStandardMaterial({ map: weatheredRoofTex, roughness: 0.88, metalness: 0.08 });

          // =========================================================================
          // 4. TERRAIN, CHAO PHRAYA RIVER, ROADS, APRON, PIER & SURROUNDINGS
          // =========================================================================
          // Base Surrounding Suburban Ground
          const groundMesh = new THREE.Mesh(
            new THREE.PlaneGeometry(520, 520),
            new THREE.MeshStandardMaterial({ color: 0x566b4c, roughness: 0.98 })
          );
          groundMesh.rotation.x = -Math.PI / 2;
          groundMesh.position.y = -0.1;
          groundMesh.receiveShadow = true;
          scene.add(groundMesh);

          // Main Weathered Concrete Compound Yard
          const sitePad = new THREE.Mesh(
            new THREE.PlaneGeometry(114.5, 214),
            new THREE.MeshStandardMaterial({ map: apronConcreteTex, roughness: 0.95 })
          );
          sitePad.rotation.x = -Math.PI / 2;
          sitePad.position.set(5.2, -0.02, 0);
          sitePad.receiveShadow = true;
          scene.add(sitePad);

          // 10-Meter Helper Grid (toggled via toolbar)
          const gridHelper = new THREE.GridHelper(260, 26, 0x0ea5e9, 0x334155);
          gridHelper.position.y = 0.09;
          gridHelper.visible = false;
          scene.add(gridHelper);

          // East River Embankment Wall & Riprap Stone Slope
          const embankment = new THREE.Mesh(
            new THREE.BoxGeometry(2.6, 2.2, 260),
            new THREE.MeshStandardMaterial({ color: 0x9aa0a4, roughness: 0.92 })
          );
          embankment.position.set(62.5, -0.65, 0);
          embankment.receiveShadow = true;
          embankment.castShadow = true;
          scene.add(embankment);

          const riprapSlope = new THREE.Mesh(
            new THREE.PlaneGeometry(4.2, 260),
            new THREE.MeshStandardMaterial({ map: riprapTex, roughness: 0.95 })
          );
          riprapSlope.rotation.x = -Math.PI / 2;
          riprapSlope.rotation.y = 0.28;
          riprapSlope.position.set(65.3, -0.78, 0);
          scene.add(riprapSlope);

          // Wide Olive-Brown Tropical River (Chao Phraya scale matching drone shots)
          const waterGeo = new THREE.PlaneGeometry(180, 380, 16, 48);
          waterGeo.rotateX(-Math.PI / 2);
          const waterPos = waterGeo.attributes.position;
          const waterBaseY = new Float32Array(waterPos.count);
          for (let i = 0; i < waterPos.count; i++) waterBaseY[i] = waterPos.getY(i);

          const waterMat = new THREE.MeshStandardMaterial({
            color: 0x626756,
            roughness: 0.24,
            metalness: 0.35,
          });
          const waterMesh = new THREE.Mesh(waterGeo, waterMat);
          waterMesh.position.set(154, -1.05, 0);
          waterMesh.receiveShadow = true;
          scene.add(waterMesh);

          // Concrete Jetty / Pier projecting into river in front of B1/B2 gap
          const pierGroup = new THREE.Group();
          const pierDeck = new THREE.Mesh(
            new THREE.BoxGeometry(19, 0.5, 4.4),
            new THREE.MeshStandardMaterial({ color: 0x4b4f4e, roughness: 0.92 })
          );
          pierDeck.position.set(72.5, -0.45, -24.5);
          pierDeck.castShadow = true; pierDeck.receiveShadow = true;
          pierGroup.add(pierDeck);
          [66, 72.5, 79].forEach((px) => {
            [-26.2, -22.8].forEach((pz) => {
              const pile = new THREE.Mesh(new THREE.CylinderGeometry(0.28, 0.3, 1.8, 8), darkSteelMat);
              pile.position.set(px, -1.25, pz);
              pierGroup.add(pile);
            });
          });
          scene.add(pierGroup);

          // River channel marker (twin concrete pilings + green sign board seen in drone shots)
          const markerGroup = new THREE.Group();
          markerGroup.position.set(79.5, -0.9, 25);
          [-0.55, 0.55].forEach((mz) => {
            const post = new THREE.Mesh(new THREE.CylinderGeometry(0.2, 0.24, 5.2, 8), concreteMat);
            post.position.set(0, 1.8, mz);
            markerGroup.add(post);
          });
          const markerBoard = new THREE.Mesh(
            new THREE.BoxGeometry(0.18, 1.4, 2.6),
            new THREE.MeshStandardMaterial({ color: 0x047857, roughness: 0.5 })
          );
          markerBoard.position.set(0, 4.1, 0);
          markerGroup.add(markerBoard);
          scene.add(markerGroup);

          // Far East Riverbank Silhouette
          const farBank = new THREE.Mesh(
            new THREE.PlaneGeometry(140, 380),
            new THREE.MeshStandardMaterial({ color: 0x4c5f44, roughness: 0.96 })
          );
          farBank.rotation.x = -Math.PI / 2;
          farBank.position.set(310, -0.04, 0);
          scene.add(farBank);

          // Roads & Subtle Realistic Markings
          const asphaltMat = new THREE.MeshStandardMaterial({ color: 0x4a4f54, roughness: 0.94 });
          const concreteRoadMat = new THREE.MeshStandardMaterial({ color: 0x7c7b77, roughness: 0.95 });
          const whiteLineMat = new THREE.MeshBasicMaterial({ color: 0xe2e8f0 });
          const yellowLineMat = new THREE.MeshBasicMaterial({ color: 0xfacc15 });

          MAP_LAYOUT.roads.forEach((r) => {
            const mat = r.id === 'R1' ? asphaltMat : concreteRoadMat;
            const road = new THREE.Mesh(new THREE.BoxGeometry(r.w, 0.08, r.d), mat);
            road.position.set(r.x, 0.02, r.z);
            road.receiveShadow = true;
            scene.add(road);

            if (r.id === 'R1') {
              // Public road lane markings
              const e1 = new THREE.Mesh(new THREE.PlaneGeometry(0.16, r.d - 1), whiteLineMat);
              e1.rotation.x = -Math.PI / 2;
              e1.position.set(r.x - r.w / 2 + 0.35, 0.075, r.z);
              scene.add(e1);
              const e2 = e1.clone();
              e2.position.x = r.x + r.w / 2 - 0.35;
              scene.add(e2);
              for (let z = r.z - r.d / 2 + 3; z < r.z + r.d / 2 - 2; z += 6) {
                const dash = new THREE.Mesh(new THREE.PlaneGeometry(0.18, 2.8), yellowLineMat);
                dash.rotation.x = -Math.PI / 2;
                dash.position.set(r.x, 0.076, z);
                scene.add(dash);
              }
            } else if (r.id === 'R3' || r.id === 'R4') {
              // Subtle concrete curb borders matching real photos
              const cMat = new THREE.MeshStandardMaterial({ color: 0x9ca3af, roughness: 0.9 });
              const cL = new THREE.Mesh(new THREE.BoxGeometry(0.22, 0.14, r.d), cMat);
              cL.position.set(r.x - r.w / 2 + 0.11, 0.06, r.z);
              const cR = cL.clone();
              cR.position.x = r.x + r.w / 2 - 0.11;
              scene.add(cL, cR);
            }
          });

          // Entrance Zebra Crosswalk on R2
          for (let i = -3; i <= 3; i++) {
            const stripe = new THREE.Mesh(new THREE.PlaneGeometry(1.7, 0.58), whiteLineMat);
            stripe.rotation.x = -Math.PI / 2;
            stripe.position.set(-50.2, 0.08, -10 + i * 1.0);
            scene.add(stripe);
          }

          // Parking Pads (P1, P2) with worn stall lines
          const padMat = new THREE.MeshStandardMaterial({ color: 0x8f9396, roughness: 0.95 });
          MAP_LAYOUT.pads.forEach((p) => {
            const pad = new THREE.Mesh(new THREE.BoxGeometry(p.w, 0.05, p.d), padMat);
            pad.position.set(p.x, 0.02, p.z);
            pad.receiveShadow = true;
            scene.add(pad);
            const cols = Math.floor((p.w - 4) / 3.4);
            for (let i = 0; i <= cols; i++) {
              const lx = p.x - (cols * 3.4) / 2 + i * 3.4;
              const line = new THREE.Mesh(new THREE.PlaneGeometry(0.11, 4.4), whiteLineMat);
              line.rotation.x = -Math.PI / 2;
              line.position.set(lx, 0.055, p.z - p.d / 2 + 3.0);
              scene.add(line);
            }
          });

          // Perimeter Fence & East Riverfront Wire/Concrete Curb Fence
          const fenceMat = new THREE.MeshStandardMaterial({ color: 0x64748b, roughness: 0.6, metalness: 0.4 });
          function addFenceSegment(x1, z1, x2, z2, height = 2.0) {
            const dx = x2 - x1;
            const dz = z2 - z1;
            const len = Math.hypot(dx, dz);
            const seg = new THREE.Mesh(new THREE.BoxGeometry(len, height, 0.16), fenceMat);
            seg.position.set((x1 + x2) / 2, height / 2, (z1 + z2) / 2);
            seg.rotation.y = -Math.atan2(dz, dx);
            seg.castShadow = true;
            scene.add(seg);
          }
          addFenceSegment(-51.6, -106, 61.6, -106, 2.0);
          addFenceSegment(-51.6, 106, 61.6, 106, 2.0);
          addFenceSegment(-51.6, -106, -51.6, -14.2, 2.0);
          addFenceSegment(-51.6, -5.8, -51.6, 106, 2.0);

          // Riverfront low concrete parapet + steel railing fence
          const riverCurb = new THREE.Mesh(new THREE.BoxGeometry(0.32, 0.65, 212), concreteMat);
          riverCurb.position.set(61.5, 0.32, 0);
          scene.add(riverCurb);
          const railMesh = new THREE.Mesh(new THREE.BoxGeometry(0.08, 0.08, 212), steelMat);
          railMesh.position.set(61.5, 1.55, 0);
          scene.add(railMesh);
          for (let rz = -104; rz <= 104; rz += 6.5) {
            const post = new THREE.Mesh(new THREE.BoxGeometry(0.12, 1.05, 0.12), steelMat);
            post.position.set(61.5, 1.1, rz);
            scene.add(post);
          }

          // Iconic Riverbank Name Sign in front of B1 ("DEPARTMENT OF PRIMARY INDUSTRIES AND MINES")
          const signCanvas = document.createElement('canvas');
          signCanvas.width = 1024; signCanvas.height = 128;
          const sc = signCanvas.getContext('2d');
          sc.fillStyle = '#d1d5db'; sc.fillRect(0, 0, 1024, 128);
          sc.fillStyle = '#475569'; sc.fillRect(0, 0, 1024, 12); sc.fillRect(0, 116, 1024, 12);
          sc.fillStyle = '#1e293b';
          sc.font = 'bold 42px Arial, sans-serif';
          sc.textAlign = 'center'; sc.textBaseline = 'middle';
          sc.fillText('DEPARTMENT OF PRIMARY INDUSTRIES AND MINES', 512, 66);
          const dpimSign = new THREE.Mesh(
            new THREE.BoxGeometry(0.28, 1.65, 24),
            [new THREE.MeshBasicMaterial({ map: new THREE.CanvasTexture(signCanvas) }), concreteMat, concreteMat, concreteMat, concreteMat, concreteMat]
          );
          dpimSign.position.set(60.6, 1.25, -55);
          scene.add(dpimSign);

          // Real Site Landmarks (small white riverfront pump shed near pier, B2 East kiosk, West solar carport)
          // 1) White pump house shed between B1 & B2 near pier
          const pumpShed = new THREE.Group();
          pumpShed.position.set(52.4, 0, -23.5);
          const pBody = new THREE.Mesh(new THREE.BoxGeometry(4.4, 3.3, 5.4), new THREE.MeshStandardMaterial({ color: 0xf8fafc, roughness: 0.5 }));
          pBody.position.y = 1.65; pBody.castShadow = true; pBody.receiveShadow = true;
          const pTrim = new THREE.Mesh(new THREE.BoxGeometry(4.6, 0.22, 5.6), new THREE.MeshStandardMaterial({ color: 0xb91c1c, roughness: 0.5 }));
          pTrim.position.y = 3.25;
          const pRoof = new THREE.Mesh(new THREE.BoxGeometry(4.9, 0.22, 5.9), lightMetalRoofMat);
          pRoof.position.y = 3.45; pRoof.rotation.z = -0.06;
          pumpShed.add(pBody, pTrim, pRoof);
          scene.add(pumpShed);

          // 2) Small brown/white guard kiosk in front of B2 East face
          const kiosk = new THREE.Group();
          kiosk.position.set(49.2, 0, 14.2);
          const kBase = new THREE.Mesh(new THREE.BoxGeometry(2.6, 1.2, 2.8), new THREE.MeshStandardMaterial({ color: 0x7c5a4a, roughness: 0.7 }));
          kBase.position.y = 0.6;
          const kWin = new THREE.Mesh(new THREE.BoxGeometry(2.5, 1.0, 2.7), windowMat);
          kWin.position.y = 1.7;
          const kRoof = new THREE.Mesh(new THREE.ConeGeometry(2.45, 1.1, 4), new THREE.MeshStandardMaterial({ color: 0x5c3d32, roughness: 0.75 }));
          kRoof.position.y = 2.7; kRoof.rotation.y = Math.PI / 4;
          kiosk.add(kBase, kWin, kRoof);
          scene.add(kiosk);

          // 3) Small solar-panel bike carport beside B2 SW entrance (matching NW drone shot)
          const bikePort = new THREE.Group();
          bikePort.position.set(3.8, 0, 22.8);
          const bpRoof = new THREE.Mesh(new THREE.BoxGeometry(2.2, 0.12, 4.8), new THREE.MeshStandardMaterial({ color: 0x0f172a, roughness: 0.2, metalness: 0.78 }));
          bpRoof.position.y = 2.4; bpRoof.rotation.z = 0.16;
          [-2.0, 2.0].forEach((bz) => {
            const p = new THREE.Mesh(new THREE.CylinderGeometry(0.06, 0.06, 2.4, 6), darkSteelMat);
            p.position.set(0, 1.2, bz);
            bikePort.add(p);
          });
          bikePort.add(bpRoof);
          scene.add(bikePort);

          // Realistic Vehicles parked near B1 (white pickup under carport + black sedan south side)
          function makeVehicle(color, isPickup = false) {
            const vg = new THREE.Group();
            const mat = new THREE.MeshStandardMaterial({ color, roughness: 0.35, metalness: 0.45 });
            const chassis = new THREE.Mesh(new THREE.BoxGeometry(isPickup ? 4.8 : 4.3, 0.75, 1.85), mat);
            chassis.position.y = 0.65;
            const cab = new THREE.Mesh(new THREE.BoxGeometry(isPickup ? 2.1 : 2.3, 0.68, 1.65), mat);
            cab.position.set(isPickup ? 0.35 : -0.1, 1.32, 0);
            const glass = new THREE.Mesh(new THREE.BoxGeometry(isPickup ? 2.14 : 2.34, 0.45, 1.5), windowMat);
            glass.position.set(isPickup ? 0.35 : -0.1, 1.3, 0);
            vg.add(chassis, cab, glass);
            return vg;
          }
          const pickup = makeVehicle(0xf8fafc, true);
          pickup.position.set(46.2, 0, -43.5);
          pickup.rotation.y = Math.PI;
          const sedan = makeVehicle(0x1e293b, false);
          sedan.position.set(34.5, 0, -34.0);
          scene.add(pickup, sedan);

          // Gate pillars & ศาลเจ้าพ่อหนู near West entrance
          [-14.2, -5.8].forEach((gz) => {
            const pillar = new THREE.Mesh(new THREE.BoxGeometry(0.9, 2.8, 0.9), concreteMat);
            pillar.position.set(-51.6, 1.4, gz);
            pillar.castShadow = true;
            scene.add(pillar);
          });
          const shrineGroup = new THREE.Group();
          shrineGroup.position.set(-50.2, 0, -15.6);
          const sBase = new THREE.Mesh(new THREE.BoxGeometry(1.1, 1.1, 1.1), concreteMat);
          sBase.position.y = 0.55;
          const sBody = new THREE.Mesh(new THREE.BoxGeometry(0.9, 0.9, 0.9), new THREE.MeshStandardMaterial({ color: 0xfef3c7, roughness: 0.5 }));
          sBody.position.y = 1.5;
          const sRoof = new THREE.Mesh(new THREE.ConeGeometry(0.85, 0.65, 4), new THREE.MeshStandardMaterial({ color: 0xd97706, roughness: 0.4 }));
          sRoof.position.y = 2.25; sRoof.rotation.y = Math.PI / 4;
          shrineGroup.add(sBase, sBody, sRoof);
          scene.add(shrineGroup);

          // Solar Street Lamps along Riverbank Walkway & Road R3
          const solarCapMat = new THREE.MeshStandardMaterial({ color: 0x1e293b, roughness: 0.25, metalness: 0.7 });
          const lampCoords = [
            [-4.5, -42], [-4.5, 4], [-4.5, 40], [-4.5, 76],
            [56.2, -78], [56.2, -40], [56.2, -6], [56.2, 24], [56.2, 56], [56.2, 86],
          ];
          lampCoords.forEach(([lx, lz]) => {
            const pole = new THREE.Mesh(new THREE.CylinderGeometry(0.08, 0.11, 5.8, 6), steelMat);
            pole.position.set(lx, 2.9, lz);
            pole.castShadow = true;
            const bulb = new THREE.Mesh(new THREE.BoxGeometry(0.55, 0.12, 0.28), lampBulbMat);
            bulb.position.set(lx - (lx > 0 ? 0.35 : -0.35), 5.65, lz);
            const pv = new THREE.Mesh(new THREE.BoxGeometry(0.85, 0.06, 0.55), solarCapMat);
            pv.position.set(lx, 5.95, lz);
            pv.rotation.z = 0.25;
            scene.add(pole, bulb, pv);
          });

          // Distant suburban context buildings (West/North/South beyond fence) for real-site immersion
          const ctxWallColors = [0xd6d3d1, 0xe7e5e4, 0xcbd5e1, 0xbfa89e, 0xd4c8be];
          const ctxRoofColors = [0x475569, 0x57534e, 0x3f4c54, 0x6b4f47];
          const ctxHouses = [
            [-82, -88, 22, 18, 7], [-90, -54, 28, 22, 8], [-82, -16, 18, 16, 6],
            [-84, 24, 24, 20, 7], [-88, 62, 22, 18, 6], [-80, 96, 26, 20, 7],
            [-28, -124, 34, 16, 7], [22, -128, 28, 18, 8], [32, 128, 32, 18, 7], [-24, 126, 26, 16, 6],
          ];
          ctxHouses.forEach(([hx, hz, hw, hd, hh], i) => {
            const box = new THREE.Mesh(
              new THREE.BoxGeometry(hw, hh, hd),
              new THREE.MeshStandardMaterial({ color: ctxWallColors[i % ctxWallColors.length], roughness: 0.9 })
            );
            box.position.set(hx, hh / 2, hz);
            const roof = new THREE.Mesh(
              new THREE.BoxGeometry(hw + 1, 0.6, hd + 1),
              new THREE.MeshStandardMaterial({ color: ctxRoofColors[i % ctxRoofColors.length], roughness: 0.9 })
            );
            roof.position.set(hx, hh + 0.3, hz);
            scene.add(box, roof);
          });

          // =========================================================================
          // 5. DETAILED 3D BUILDING & SYSTEM BUILDERS (PHOTO-ACCURATE)
          // =========================================================================
          const interactiveMeshes = [];
          const buildingGroups = {};
          const labelElements = [];
          const labelsLayer = document.getElementById('labels-layer');
          let labelsVisible = true;

          function registerBuilding(data, group) {
            group.traverse((obj) => {
              if (obj.isMesh) {
                obj.castShadow = true;
                obj.receiveShadow = true;
                obj.userData.buildingId = data.id;
                interactiveMeshes.push(obj);
              }
            });
            scene.add(group);
            buildingGroups[data.id] = group;

            // Create 2D projected label element
            const lbl = document.createElement('div');
            lbl.className = 'map-label';
            lbl.innerHTML = `<span class="dot" style="background:${data.color}"></span><span>${data.id} · ${data.name.split(' (')[0]}</span>`;
            lbl.addEventListener('click', () => selectBuilding(data.id, true));
            labelsLayer.appendChild(lbl);
            labelElements.push({
              el: lbl,
              id: data.id,
              pos: new THREE.Vector3(data.x, data.h + 2.6, data.z),
            });
          }

          function addWindowRows(group, w, d, h, options = {}) {
            const sideWin = options.side !== false;
            const frontBackWin = options.frontBack !== false;
            const winH = options.winH || 1.3;
            const rows = options.rows || (h >= 8.5 ? 2 : 1);

            for (let r = 0; r < rows; r++) {
              const wy = 2.2 + r * 3.1;
              if (wy + winH / 2 > h - 1.0) continue;

              if (frontBackWin) {
                const countX = Math.max(2, Math.floor((w - 3) / 4.2));
                for (let i = 0; i < countX; i++) {
                  const wx = -((countX - 1) * 4.0) / 2 + i * 4.0;
                  const wf = new THREE.Mesh(new THREE.BoxGeometry(2.1, winH, 0.14), windowMat);
                  wf.position.set(wx, wy, d / 2 + 0.04);
                  const wb = wf.clone();
                  wb.position.z = -d / 2 - 0.04;
                  group.add(wf, wb);
                }
              }
              if (sideWin) {
                const countZ = Math.max(2, Math.floor((d - 3) / 4.2));
                for (let i = 0; i < countZ; i++) {
                  const wz = -((countZ - 1) * 4.0) / 2 + i * 4.0;
                  const wl = new THREE.Mesh(new THREE.BoxGeometry(0.14, winH, 2.1), windowMat);
                  wl.position.set(-w / 2 - 0.04, wy, wz);
                  const wr = wl.clone();
                  wr.position.x = w / 2 + 0.04;
                  group.add(wl, wr);
                }
              }
            }
          }

          function createGabledRoof(w, d, ridgeH, roofMat, axis = 'x') {
            const shape = new THREE.Shape();
            const span = axis === 'x' ? d : w;
            const len = axis === 'x' ? w : d;
            shape.moveTo(-span / 2 - 0.4, 0);
            shape.lineTo(0, ridgeH);
            shape.lineTo(span / 2 + 0.4, 0);
            shape.closePath();

            const geo = new THREE.ExtrudeGeometry(shape, { depth: len + 0.8, bevelEnabled: false });
            geo.translate(0, 0, -(len + 0.8) / 2);
            if (axis === 'x') geo.rotateY(Math.PI / 2);
            const mesh = new THREE.Mesh(geo, roofMat);
            return mesh;
          }

          function createGabledBlock(data, opts = {}) {
            const g = new THREE.Group();
            g.position.set(data.x, 0, data.z);
            const wallMat = new THREE.MeshStandardMaterial({ color: data.color, roughness: 0.78, metalness: 0.06 });
            const roofMat = opts.roofMat || new THREE.MeshStandardMaterial({ color: data.roofColor, roughness: 0.65, metalness: 0.14 });
            const ridgeH = opts.ridgeH || 2.4;
            const wallH = data.h - ridgeH;

            const plinth = new THREE.Mesh(new THREE.BoxGeometry(data.w + 0.5, 0.35, data.d + 0.5), concreteMat);
            plinth.position.y = 0.175;
            const body = new THREE.Mesh(new THREE.BoxGeometry(data.w, wallH, data.d), wallMat);
            body.position.y = wallH / 2;
            const axis = opts.axis || (data.w >= data.d ? 'x' : 'z');
            const roof = createGabledRoof(data.w, data.d, ridgeH, roofMat, axis);
            roof.position.y = wallH;
            g.add(plinth, body, roof);

            addWindowRows(g, data.w, data.d, wallH, opts.windows || {});

            if (opts.vents) {
              const vCount = opts.vents;
              for (let i = 0; i < vCount; i++) {
                const vx = axis === 'x' ? -data.w * 0.36 + (i * data.w * 0.72) / Math.max(1, vCount - 1) : 0;
                const vz = axis === 'z' ? -data.d * 0.36 + (i * data.d * 0.72) / Math.max(1, vCount - 1) : 0;
                const vent = new THREE.Mesh(new THREE.CylinderGeometry(0.42, 0.5, 0.68, 10), steelMat);
                vent.position.set(vx, wallH + ridgeH + 0.18, vz);
                g.add(vent);
              }
            }
            return g;
          }

          // --- B1: Pink 2-Story Laboratory Building (30 x 40 m, 3 connected wings + recessed white decks) ---
          function buildB1(data) {
            const g = new THREE.Group();
            g.position.set(data.x, 0, data.z);
            const pinkMat = new THREE.MeshStandardMaterial({ color: '#f1c2d6', roughness: 0.7 });
            const whiteTrimMat = new THREE.MeshStandardMaterial({ color: '#f1f5f9', roughness: 0.6 });
            const darkAwningMat = new THREE.MeshStandardMaterial({ color: '#474c52', roughness: 0.72 });
            const frameMat = new THREE.MeshStandardMaterial({ color: '#334155', roughness: 0.55 });

            const h2 = 7.4;

            // South Wing (2-story pink block facing river with white carport canopy)
            const sBody = new THREE.Mesh(new THREE.BoxGeometry(26.5, h2, 13.5), pinkMat);
            sBody.position.set(-1.5, h2 / 2, 13.25);
            const sParapet = new THREE.Mesh(new THREE.BoxGeometry(27.0, 0.55, 14.0), whiteTrimMat);
            sParapet.position.set(-1.5, h2 + 0.2, 13.25);
            const sRoof = createGabledRoof(24.5, 11.8, 1.0, lightMetalRoofMat, 'z');
            sRoof.position.set(-1.5, h2 + 0.15, 13.25);
            // Continuous horizontal lab windows on South & East faces
            [2.4, 5.4].forEach((wy) => {
              const sWin = new THREE.Mesh(new THREE.BoxGeometry(21, 1.25, 0.16), windowMat);
              sWin.position.set(-1.8, wy, 20.08);
              const eWin = new THREE.Mesh(new THREE.BoxGeometry(0.16, 1.25, 9.6), windowMat);
              eWin.position.set(11.82, wy, 13.25);
              g.add(sWin, eWin);
            });
            // AC outdoor condenser boxes along south pink wall
            [-9.5, -5.5, 0.5, 6.2].forEach((ax) => {
              const ac = new THREE.Mesh(new THREE.BoxGeometry(0.9, 0.68, 0.42), whiteTrimMat);
              ac.position.set(ax, 4.3, 20.22);
              g.add(ac);
            });
            // White sloped entrance carport awning jutting East over pickup truck
            const sCarport = new THREE.Mesh(new THREE.BoxGeometry(4.2, 0.22, 9.0), whiteTrimMat);
            sCarport.position.set(13.0, 3.3, 14.2);
            sCarport.rotation.z = -0.06;
            [10.2, 18.2].forEach((cz) => {
              const cp = new THREE.Mesh(new THREE.CylinderGeometry(0.08, 0.08, 3.3, 6), frameMat);
              cp.position.set(14.6, 1.65, cz);
              g.add(cp);
            });

            // Center Recessed Wing (main entrance + dark grey canopy + white skylight penthouse)
            const mBody = new THREE.Mesh(new THREE.BoxGeometry(23.5, h2 - 0.2, 13.0), pinkMat);
            mBody.position.set(-3.0, (h2 - 0.2) / 2, 0);
            const mRoof = createGabledRoof(22.0, 11.4, 1.5, lightMetalRoofMat, 'x');
            mRoof.position.set(-3.0, h2 - 0.2, 0);
            const mAwning = new THREE.Mesh(new THREE.BoxGeometry(5.6, 0.36, 9.6), darkAwningMat);
            mAwning.position.set(11.3, 3.8, 0.2);
            [-4.0, 4.4].forEach((cz) => {
              const cp = new THREE.Mesh(new THREE.BoxGeometry(0.24, 3.8, 0.24), darkAwningMat);
              cp.position.set(13.7, 1.9, cz);
              g.add(cp);
            });
            // Upper center dark recessed window gallery
            const mWin = new THREE.Mesh(new THREE.BoxGeometry(0.18, 1.4, 8.8), windowMat);
            mWin.position.set(8.8, 5.4, 0);

            // North Wing (tall 2-story fume-hood lab wing facing East river)
            const nBody = new THREE.Mesh(new THREE.BoxGeometry(29.0, h2 + 0.2, 13.5), pinkMat);
            nBody.position.set(-0.2, (h2 + 0.2) / 2, -13.25);
            const nParapet = new THREE.Mesh(new THREE.BoxGeometry(29.5, 0.5, 14.0), whiteTrimMat);
            nParapet.position.set(-0.2, h2 + 0.4, -13.25);
            const nRoof = createGabledRoof(27.0, 11.8, 0.9, lightMetalRoofMat, 'z');
            nRoof.position.set(-0.2, h2 + 0.2, -13.25);
            // Ribbon windows + vertical stainless lab exhaust ducts on East river facade
            [2.4, 5.4].forEach((wy) => {
              const nw = new THREE.Mesh(new THREE.BoxGeometry(0.16, 1.25, 10.6), windowMat);
              nw.position.set(14.35, wy, -13.25);
              g.add(nw);
            });
            [-17.2, -14.8, -11.4].forEach((dz) => {
              const duct = new THREE.Mesh(new THREE.CylinderGeometry(0.2, 0.2, 9.0, 8), steelMat);
              duct.position.set(14.55, 4.5, dz);
              g.add(duct);
            });
            // West wing side windows
            [2.4, 5.4].forEach((wy) => {
              const ww = new THREE.Mesh(new THREE.BoxGeometry(0.16, 1.25, 34), windowMat);
              ww.position.set(-14.8, wy, 0);
              g.add(ww);
            });

            g.add(sBody, sParapet, sRoof, sCarport, mBody, mRoof, mAwning, mWin, nBody, nParapet, nRoof);
            return g;
          }

          // --- B2: Blue Particle Separation Building (40 x 40 m, horizontal grey cladding, roll-up doors, solar array) ---
          function buildB2(data) {
            const g = new THREE.Group();
            g.position.set(data.x, 0, data.z);
            const blueWallMat = new THREE.MeshStandardMaterial({ color: '#3ea4db', roughness: 0.65, metalness: 0.08 });
            const solarMat = new THREE.MeshStandardMaterial({ color: 0x0f172a, roughness: 0.16, metalness: 0.85 });
            const doorMat = new THREE.MeshStandardMaterial({ color: '#b5afa2', roughness: 0.65 });
            const openDarkMat = new THREE.MeshStandardMaterial({ color: '#1f2937', roughness: 0.9 });

            const bayD = 13.2;
            const wallH = 8.4;
            const ridgeH = 2.9;

            [-bayD - 0.1, 0, bayD + 0.1].forEach((bz, idx) => {
              // Main blue structural box
              const bay = new THREE.Mesh(new THREE.BoxGeometry(40, wallH, bayD), blueWallMat);
              bay.position.set(0, wallH / 2, bz);
              const roof = createGabledRoof(40, bayD, ridgeH, lightMetalRoofMat, 'x');
              roof.position.set(0, wallH, bz);
              g.add(bay, roof);

              // Grey gable end triangle filler panels
              const triShape = new THREE.Shape();
              triShape.moveTo(-bayD / 2, 0); triShape.lineTo(0, ridgeH - 0.1); triShape.lineTo(bayD / 2, 0); triShape.closePath();
              const triGeo = new THREE.ShapeGeometry(triShape);
              triGeo.rotateY(Math.PI / 2);
              const triMat = new THREE.MeshStandardMaterial({ color: '#8f969e', roughness: 0.6, side: THREE.DoubleSide });
              const triE = new THREE.Mesh(triGeo, triMat);
              triE.position.set(20.05, wallH, bz);
              const triW = triE.clone();
              triW.position.set(-20.05, wallH, bz);
              g.add(triE, triW);

              // 5 round metallic turbo vents per bay ridge (15 total)
              for (let x = -15; x <= 15; x += 7.5) {
                const v = new THREE.Mesh(new THREE.CylinderGeometry(0.42, 0.48, 0.6, 10), steelMat);
                v.position.set(x, wallH + ridgeH + 0.22, bz);
                g.add(v);
              }

              // East facade cladding: Middle & South bays wrapped in ribbed silver-grey upper band!
              if (idx === 1 || idx === 2) {
                const eastBand = new THREE.Mesh(new THREE.BoxGeometry(0.6, 4.7, bayD + 0.1), claddingMat);
                eastBand.position.set(20.1, 6.25, bz);
                g.add(eastBand);
              } else {
                // North bay East face: full sky-blue 2-story with 3x2 dark-framed office windows!
                [2.4, 5.6].forEach((wy) => {
                  [-4.0, 0.2, 4.0].forEach((wz) => {
                    const wf = new THREE.Mesh(new THREE.BoxGeometry(0.18, 1.4, 1.8), windowMat);
                    wf.position.set(20.06, wy, bz + wz);
                    g.add(wf);
                  });
                });
                // Red/orange vertical roof access ladder at seam between North & Middle bays
                const ladder = new THREE.Mesh(new THREE.BoxGeometry(0.14, 8.6, 0.52), new THREE.MeshStandardMaterial({ color: 0xea580c, roughness: 0.5 }));
                ladder.position.set(20.22, 4.3, bz + bayD / 2 - 0.1);
                g.add(ladder);
              }

              // South exterior corrugated band wrapping around South bay
              if (idx === 2) {
                const southBand = new THREE.Mesh(new THREE.BoxGeometry(40.4, 4.7, 0.6), claddingMat);
                southBand.position.set(0, 6.25, bz + bayD / 2 + 0.1);
                g.add(southBand);
              }

              // West facade (matching image_88fe5a.jpg!): corrugated upper band + large roll-up truck doors!
              if (idx === 0) {
                // NW corner keeps exposed sky-blue wall with 2 stacked windows
                [2.6, 5.8].forEach((wy) => {
                  const nw = new THREE.Mesh(new THREE.BoxGeometry(0.18, 1.35, 1.5), windowMat);
                  nw.position.set(-20.06, wy, bz - 3.8);
                  g.add(nw);
                });
                const wBand0 = new THREE.Mesh(new THREE.BoxGeometry(0.65, 4.7, 8.2), claddingMat);
                wBand0.position.set(-20.1, 6.25, bz + 2.5);
                const door0 = new THREE.Mesh(new THREE.BoxGeometry(0.24, 3.8, 5.8), openDarkMat);
                door0.position.set(-20.02, 1.9, bz + 2.8);
                g.add(wBand0, door0);
              } else if (idx === 1) {
                const wBand1 = new THREE.Mesh(new THREE.BoxGeometry(0.65, 4.7, bayD + 0.1), claddingMat);
                wBand1.position.set(-20.1, 6.25, bz);
                const door1 = new THREE.Mesh(new THREE.BoxGeometry(0.24, 3.8, 6.0), doorMat);
                door1.position.set(-20.02, 1.9, bz);
                g.add(wBand1, door1);
              } else {
                const wBand2 = new THREE.Mesh(new THREE.BoxGeometry(0.65, 4.7, bayD + 0.1), claddingMat);
                wBand2.position.set(-20.1, 6.25, bz);
                g.add(wBand2);
              }

              // 12 Solar panels (2 rows x 6 cols with maintenance walkway gap after col 2!) on south slope of North bay
              if (idx === 0) {
                const slopeAngle = Math.atan2(ridgeH, bayD / 2 + 0.4);
                const colOffsets = [1.5, 3.9, 7.6, 10.0, 12.4, 14.8];
                for (let row = 0; row < 2; row++) {
                  colOffsets.forEach((cx) => {
                    const panel = new THREE.Mesh(new THREE.BoxGeometry(2.05, 0.12, 1.55), solarMat);
                    const zLocal = bz + 1.45 + row * 1.9;
                    const yLocal = wallH + ridgeH - Math.tan(slopeAngle) * (zLocal - bz) + 0.2;
                    panel.position.set(cx, yLocal, zLocal);
                    panel.rotation.x = slopeAngle;
                    g.add(panel);
                  });
                }
              }
            });

            // Subtle blue base trim band
            const trim = new THREE.Mesh(new THREE.BoxGeometry(40.3, 0.35, 40.3), concreteMat);
            trim.position.y = 0.175;
            g.add(trim);
            return g;
          }

          // --- WWT1: Chemical Waste Water Treatment System (between B2 & B7, big blue tank at EAST river side!) ---
          function buildWWT1(data) {
            const g = new THREE.Group();
            g.position.set(data.x, 0, data.z);
            const blueTankMat = new THREE.MeshStandardMaterial({ color: 0x1d68c4, roughness: 0.34, metalness: 0.18 });
            const whiteTankMat = new THREE.MeshStandardMaterial({ color: 0xf1f5f9, roughness: 0.45, metalness: 0.1 });

            const base = new THREE.Mesh(new THREE.BoxGeometry(data.w, 0.28, data.d), concreteMat);
            base.position.y = 0.14;
            g.add(base);

            // Yellow perimeter safety curb
            const curbN = new THREE.Mesh(new THREE.BoxGeometry(data.w, 0.36, 0.22), yellowSafetyMat);
            curbN.position.set(0, 0.18, -data.d / 2 + 0.11);
            const curbS = curbN.clone(); curbS.position.z = data.d / 2 - 0.11;
            const curbW = new THREE.Mesh(new THREE.BoxGeometry(0.22, 0.36, data.d), yellowSafetyMat);
            curbW.position.set(-data.w / 2 + 0.11, 0.18, 0);
            const curbE = curbW.clone(); curbE.position.x = data.w / 2 - 0.11;
            g.add(curbN, curbS, curbW, curbE);

            // Cream open steel-truss gable canopy frame
            const colH = 5.4;
            const xCols = [-13.6, -6.8, 0, 6.8, 13.6];
            const zCols = [-2.5, 2.5];
            xCols.forEach((cx) => {
              zCols.forEach((cz) => {
                const post = new THREE.Mesh(new THREE.BoxGeometry(0.18, colH, 0.18), creamFrameMat);
                post.position.set(cx, colH / 2 + 0.25, cz);
                g.add(post);
              });
              const beam = new THREE.Mesh(new THREE.BoxGeometry(0.16, 0.18, 5.2), creamFrameMat);
              beam.position.set(cx, colH + 0.25, 0);
              g.add(beam);
            });
            zCols.forEach((cz) => {
              const eave = new THREE.Mesh(new THREE.BoxGeometry(27.8, 0.2, 0.18), creamFrameMat);
              eave.position.set(0, colH + 0.25, cz);
              const rail = new THREE.Mesh(new THREE.BoxGeometry(27.6, 0.14, 0.14), creamFrameMat);
              rail.position.set(0, 3.1, cz);
              g.add(eave, rail);
            });

            // Cross X-bracing on the prominent EAST end facing the river
            const diag1 = new THREE.Mesh(new THREE.BoxGeometry(0.1, 3.8, 0.1), creamFrameMat);
            diag1.position.set(13.6, 2.9, 0); diag1.rotation.x = 0.78;
            const diag2 = diag1.clone(); diag2.rotation.x = -0.78;
            g.add(diag1, diag2);

            const canopyRoof = createGabledRoof(29.0, 5.9, 1.35, lightMetalRoofMat, 'x');
            canopyRoof.position.y = colH + 0.35;
            g.add(canopyRoof);

            // Large BRIGHT BLUE cylindrical storage tank on the EAST end (closest to river, matching real drone photos!)
            const mainTank = new THREE.Mesh(new THREE.CylinderGeometry(1.5, 1.5, 3.8, 22), blueTankMat);
            mainTank.position.set(11.0, 2.2, 0);
            const mainDome = new THREE.Mesh(new THREE.SphereGeometry(1.5, 22, 12, 0, Math.PI * 2, 0, Math.PI / 2), blueTankMat);
            mainDome.position.set(11.0, 4.1, 0);
            g.add(mainTank, mainDome);

            // PPE Safety sign facing East/South
            const sCan = document.createElement('canvas');
            sCan.width = 128; sCan.height = 128;
            const sCtx = sCan.getContext('2d');
            sCtx.fillStyle = '#ffffff'; sCtx.fillRect(0, 0, 128, 128);
            sCtx.strokeStyle = '#dc2626'; sCtx.lineWidth = 6; sCtx.strokeRect(4, 4, 120, 120);
            sCtx.fillStyle = '#1d4ed8';
            [32, 64, 96].forEach((px) => { sCtx.beginPath(); sCtx.arc(px, 82, 12, 0, Math.PI * 2); sCtx.fill(); });
            sCtx.fillStyle = '#dc2626';
            [32, 64, 96].forEach((px) => { sCtx.beginPath(); sCtx.arc(px, 40, 12, 0, Math.PI * 2); sCtx.fill(); });
            const signPlane = new THREE.Mesh(new THREE.PlaneGeometry(0.9, 0.9), new THREE.MeshBasicMaterial({ map: new THREE.CanvasTexture(sCan) }));
            signPlane.position.set(12.52, 2.8, 0);
            signPlane.rotation.y = Math.PI / 2;
            g.add(signPlane);

            // Yellow vertical ladder next to blue tank
            const ladder = new THREE.Group();
            ladder.position.set(9.1, 0.3, 0.9);
            const railL = new THREE.Mesh(new THREE.BoxGeometry(0.06, 4.3, 0.06), yellowSafetyMat);
            railL.position.set(-0.2, 2.15, 0);
            const railR = railL.clone(); railR.position.x = 0.2;
            ladder.add(railL, railR);
            for (let y = 0.5; y <= 4.0; y += 0.45) {
              const rung = new THREE.Mesh(new THREE.BoxGeometry(0.42, 0.05, 0.05), yellowSafetyMat);
              rung.position.y = y;
              ladder.add(rung);
            }
            g.add(ladder);

            // White chemical dosing tank + agitator motor
            const chemTank = new THREE.Mesh(new THREE.CylinderGeometry(1.0, 1.0, 2.7, 16), whiteTankMat);
            chemTank.position.set(5.4, 1.6, 0.1);
            const motor = new THREE.Mesh(new THREE.CylinderGeometry(0.28, 0.28, 0.58, 10), darkSteelMat);
            motor.position.set(5.4, 3.25, 0.1);
            g.add(chemTank, motor);

            // Filter press with stacked plates & hydraulic cylinder
            const fpFrame = new THREE.Mesh(new THREE.BoxGeometry(4.4, 1.8, 1.6), darkSteelMat);
            fpFrame.position.set(-0.5, 1.2, 0);
            g.add(fpFrame);
            for (let i = 0; i < 8; i++) {
              const plate = new THREE.Mesh(new THREE.BoxGeometry(0.18, 1.35, 1.25), whiteTankMat);
              plate.position.set(-2.0 + i * 0.35, 1.35, 0);
              g.add(plate);
            }
            const piston = new THREE.Mesh(new THREE.CylinderGeometry(0.2, 0.2, 1.2, 10), steelMat);
            piston.rotation.z = Math.PI / 2;
            piston.position.set(1.8, 1.35, 0);
            g.add(piston);

            // Tall blue rectangular clarifier tank (West side) + yellow catwalk
            const clarifier = new THREE.Mesh(new THREE.BoxGeometry(4.2, 3.8, 2.7), blueTankMat);
            clarifier.position.set(-7.6, 2.15, -0.2);
            const catwalk = new THREE.Mesh(new THREE.BoxGeometry(4.6, 0.14, 1.0), yellowSafetyMat);
            catwalk.position.set(-7.6, 4.15, 0.8);
            const handrail = new THREE.Mesh(new THREE.BoxGeometry(4.6, 0.85, 0.06), yellowSafetyMat);
            handrail.position.set(-7.6, 4.6, 1.25);
            g.add(clarifier, catwalk, handrail);

            // Electrical control cabinet
            const cabinet = new THREE.Mesh(new THREE.BoxGeometry(1.1, 1.8, 0.7), whiteTankMat);
            cabinet.position.set(-12.2, 1.2, 1.1);
            const screen = new THREE.Mesh(new THREE.PlaneGeometry(0.45, 0.3), new THREE.MeshBasicMaterial({ color: 0x38bdf8 }));
            screen.position.set(-12.2, 1.65, 1.46);
            g.add(cabinet, screen);

            // Connecting steel pipes running south into B7 green North wall (local z = +5.4)
            [-8.4, -1.8, 5.2].forEach((px) => {
              const pipe = new THREE.Mesh(new THREE.CylinderGeometry(0.14, 0.14, 4.4, 8), steelMat);
              pipe.rotation.x = Math.PI / 2;
              pipe.position.set(px, 3.6, 3.8);
              const rise = new THREE.Mesh(new THREE.CylinderGeometry(0.14, 0.14, 2.2, 8), steelMat);
              rise.position.set(px, 2.5, 1.6);
              g.add(pipe, rise);
            });

            return g;
          }

          // --- B7: Pastel Green Hydrometallurgy Building (40 x 15 m, stepped shoulder wings + dark weathered roof) ---
          function buildB7(data) {
            const g = new THREE.Group();
            g.position.set(data.x, 0, data.z);
            const greenMat = new THREE.MeshStandardMaterial({ color: '#73cf78', roughness: 0.78 });
            const openDarkMat = new THREE.MeshStandardMaterial({ color: '#1e293b', roughness: 0.9 });

            // Center High Bay (width 40, depth 9.0)
            const cBody = new THREE.Mesh(new THREE.BoxGeometry(40, 7.4, 9.0), greenMat);
            cBody.position.y = 3.7;
            const cRoof = createGabledRoof(40, 9.4, 2.4, darkWeatheredRoofMat, 'x');
            cRoof.position.y = 7.4;

            // North stepped side wing + dark lean-to roof
            const nWing = new THREE.Mesh(new THREE.BoxGeometry(40, 4.3, 3.0), greenMat);
            nWing.position.set(0, 2.15, -6.0);
            const nRoof = new THREE.Mesh(new THREE.BoxGeometry(40.6, 0.22, 3.6), darkWeatheredRoofMat);
            nRoof.position.set(0, 4.55, -6.0); nRoof.rotation.x = -0.22;

            // South stepped side wing + dark lean-to roof
            const sWing = new THREE.Mesh(new THREE.BoxGeometry(40, 4.3, 3.0), greenMat);
            sWing.position.set(0, 2.15, 6.0);
            const sRoof = new THREE.Mesh(new THREE.BoxGeometry(40.6, 0.22, 3.6), darkWeatheredRoofMat);
            sRoof.position.set(0, 4.55, 6.0); sRoof.rotation.x = 0.22;

            // Distinctive green structural pilasters along East gable wall facing river
            [-4.3, 4.3].forEach((pz) => {
              const col = new THREE.Mesh(new THREE.BoxGeometry(0.55, 7.6, 0.55), greenMat);
              col.position.set(20.1, 3.8, pz);
              g.add(col);
            });
            const beam = new THREE.Mesh(new THREE.BoxGeometry(0.5, 0.55, 9.4), greenMat);
            beam.position.set(20.1, 4.9, 0);
            const doorS = new THREE.Mesh(new THREE.BoxGeometry(0.2, 2.9, 2.2), openDarkMat);
            doorS.position.set(20.04, 1.45, 5.9);
            g.add(beam, doorS);

            // Clerestory dark louver strip above side wings
            [-4.54, 4.54].forEach((wz) => {
              const strip = new THREE.Mesh(new THREE.BoxGeometry(36, 1.15, 0.14), windowMat);
              strip.position.set(0, 6.1, wz);
              g.add(strip);
            });

            // 6 round metallic turbo vents on main ridge + thin vertical exhaust pipe
            for (let i = 0; i < 6; i++) {
              const vx = -15.5 + i * 6.2;
              const vent = new THREE.Mesh(new THREE.CylinderGeometry(0.4, 0.48, 0.65, 10), steelMat);
              vent.position.set(vx, 9.95, 0);
              g.add(vent);
            }
            const thinPipe = new THREE.Mesh(new THREE.CylinderGeometry(0.14, 0.14, 2.6, 8), steelMat);
            thinPipe.position.set(-4.5, 10.6, 1.6);
            g.add(cBody, cRoof, nWing, nRoof, sWing, sRoof, thinPipe);
            return g;
          }

          // --- WWT2: Stainless Scrubber & Wastewater System (EAST green wall of B7 facing river!) ---
          function buildWWT2(data) {
            const g = new THREE.Group();
            g.position.set(data.x, 0, data.z);
            const ssMat = new THREE.MeshStandardMaterial({ color: 0xd4d8dd, roughness: 0.28, metalness: 0.78 });
            const unitMat = new THREE.MeshStandardMaterial({ color: 0xe5e7eb, roughness: 0.45, metalness: 0.3 });
            const blueOutMat = new THREE.MeshBasicMaterial({ color: 0x2563eb });
            const ductMat = new THREE.MeshStandardMaterial({ color: 0xb6bcc2, roughness: 0.4, metalness: 0.55 });

            // Base pad + yellow safety perimeter lines
            const base = new THREE.Mesh(new THREE.BoxGeometry(data.w, 0.18, data.d), concreteMat);
            base.position.y = 0.09;
            g.add(base);
            const yNorth = new THREE.Mesh(new THREE.BoxGeometry(data.w, 0.22, 0.18), yellowSafetyMat);
            yNorth.position.set(0, 0.11, -data.d / 2 + 0.09);
            const ySouth = yNorth.clone(); ySouth.position.z = data.d / 2 - 0.09;
            const yWest = new THREE.Mesh(new THREE.BoxGeometry(0.18, 0.22, data.d), yellowSafetyMat);
            yWest.position.set(-data.w / 2 + 0.09, 0.11, 0);
            const yEast = yWest.clone(); yEast.position.x = data.w / 2 - 0.09;
            g.add(yNorth, ySouth, yWest, yEast);

            // Pair of vertical stainless steel tanks on SOUTH side (matching image_875ad9.jpg bottom-center!)
            const tankTall = new THREE.Mesh(new THREE.CylinderGeometry(1.38, 1.38, 5.0, 20), ssMat);
            tankTall.position.set(-1.6, 2.65, 6.4);
            const tankMid = new THREE.Mesh(new THREE.CylinderGeometry(1.18, 1.18, 3.6, 20), ssMat);
            tankMid.position.set(-0.2, 1.95, 3.9);
            g.add(tankTall, tankMid);

            // White chiller / control cabinet facing river with dark grille & glowing red beacon
            const chiller = new THREE.Mesh(new THREE.BoxGeometry(1.65, 2.25, 1.75), new THREE.MeshStandardMaterial({ color: 0xf8fafc, roughness: 0.4 }));
            chiller.position.set(2.3, 1.25, 4.4);
            const grill = new THREE.Mesh(new THREE.BoxGeometry(0.08, 1.0, 1.3), darkSteelMat);
            grill.position.set(3.12, 1.4, 4.4);
            const beacon = new THREE.Mesh(new THREE.CylinderGeometry(0.12, 0.12, 0.4, 8), new THREE.MeshStandardMaterial({ color: 0xef4444, emissive: 0xef4444, emissiveIntensity: 0.85 }));
            beacon.position.set(2.3, 2.65, 4.4);
            g.add(chiller, grill, beacon);

            // 3 Rectangular treatment / scrubber chambers lined up N-S along B7 East green wall
            const unitZs = [-5.4, -0.5, 1.9];
            unitZs.forEach((uz, idx) => {
              const box = new THREE.Mesh(new THREE.BoxGeometry(2.3, 2.15, 2.6), unitMat);
              box.position.set(-0.8, 1.2, uz);
              const hatch = new THREE.Mesh(new THREE.BoxGeometry(1.15, 0.14, 1.35), steelMat);
              hatch.position.set(-0.8, 2.34, uz);
              g.add(box, hatch);

              // Overhead angled duct emerging straight from B7 East green wall (local x = -5.0)
              const wallStub = new THREE.Mesh(new THREE.CylinderGeometry(0.28, 0.28, 1.2, 10), ductMat);
              wallStub.rotation.z = Math.PI / 2;
              wallStub.position.set(-4.5, 4.4, uz);
              const slant = new THREE.Mesh(new THREE.CylinderGeometry(0.26, 0.26, 3.6, 10), ductMat);
              slant.rotation.z = 0.68;
              slant.position.set(-2.6, 3.1, uz);
              g.add(wallStub, slant);

              // Tall vertical stainless steel exhaust stack standing along East riverside yellow border
              const sx = 2.3;
              const sz = uz;
              const baseFrame = new THREE.Mesh(new THREE.BoxGeometry(1.25, 0.88, 1.25), darkSteelMat);
              baseFrame.position.set(sx, 0.58, sz);
              const blower = new THREE.Mesh(new THREE.CylinderGeometry(0.42, 0.42, 0.58, 12), unitMat);
              blower.position.set(sx - 0.55, 1.2, sz);
              const motor = new THREE.Mesh(new THREE.BoxGeometry(0.45, 0.4, 0.42), new THREE.MeshStandardMaterial({ color: 0x1e3a8a, roughness: 0.4 }));
              motor.position.set(sx - 0.55, 1.18, sz + 0.5);

              const stackH = idx === 0 ? 8.2 : 8.8;
              const stack = new THREE.Mesh(new THREE.CylinderGeometry(0.26, 0.29, stackH, 12), ssMat);
              stack.position.set(sx, stackH / 2 + 0.8, sz);
              const elbow = new THREE.Mesh(new THREE.CylinderGeometry(0.27, 0.27, 0.72, 12), ssMat);
              elbow.rotation.z = Math.PI / 2;
              elbow.position.set(sx + 0.24, stackH + 0.8, sz);
              const outCap = new THREE.Mesh(new THREE.CircleGeometry(0.23, 12), blueOutMat);
              outCap.rotation.y = Math.PI / 2;
              outCap.position.set(sx + 0.62, stackH + 0.8, sz);

              g.add(baseFrame, blower, motor, stack, elbow, outCap);
            });

            // Horizontal steel pipe rack linking the 3 scrubber chambers
            const rack = new THREE.Mesh(new THREE.BoxGeometry(0.16, 0.16, 10.6), steelMat);
            rack.position.set(-2.0, 2.7, -1.8);
            g.add(rack);
            return g;
          }

          // --- B8: Pyrometallurgy Building (40 x 15 m, warm salmon-peach lower wall + horizontal grey cladding + clean grey roof) ---
          function buildB8(data) {
            const g = new THREE.Group();
            g.position.set(data.x, 0, data.z);
            const peachWallMat = new THREE.MeshStandardMaterial({ color: '#e6a395', roughness: 0.74 });
            const openDarkMat = new THREE.MeshStandardMaterial({ color: '#1f2937', roughness: 0.9 });

            const wallH = 7.4;
            const ridgeH = 2.4;

            const body = new THREE.Mesh(new THREE.BoxGeometry(40, wallH, 15), peachWallMat);
            body.position.y = wallH / 2;
            const roof = createGabledRoof(40, 15.2, ridgeH, lightMetalRoofMat, 'x');
            roof.position.y = wallH;

            // Ribbed horizontal silver-grey upper cladding wrapping ALL 4 faces (matching image_875ad9.jpg & image_882cb8.jpg!)
            const band = new THREE.Mesh(new THREE.BoxGeometry(40.55, 3.6, 15.55), claddingMat);
            band.position.y = 5.6;

            // Grey gable triangle fillers
            const triShape = new THREE.Shape();
            triShape.moveTo(-7.5, 0); triShape.lineTo(0, ridgeH - 0.1); triShape.lineTo(7.5, 0); triShape.closePath();
            const triGeo = new THREE.ShapeGeometry(triShape); triGeo.rotateY(Math.PI / 2);
            const triMat = new THREE.MeshStandardMaterial({ color: '#8f969e', roughness: 0.6, side: THREE.DoubleSide });
            const triE = new THREE.Mesh(triGeo, triMat); triE.position.set(20.06, wallH, 0);
            const triW = triE.clone(); triW.position.set(-20.06, wallH, 0);

            // Large open industrial roll-up doorway on North-East / East riverside wall
            const doorE = new THREE.Mesh(new THREE.BoxGeometry(0.24, 3.4, 4.2), openDarkMat);
            doorE.position.set(20.04, 1.7, -3.6);
            const doorN = new THREE.Mesh(new THREE.BoxGeometry(4.6, 3.4, 0.24), openDarkMat);
            doorN.position.set(11.0, 1.7, -7.54);

            // 6 round metallic turbo vents on ridge
            for (let i = 0; i < 6; i++) {
              const vent = new THREE.Mesh(new THREE.CylinderGeometry(0.42, 0.48, 0.62, 10), steelMat);
              vent.position.set(-15.5 + i * 6.2, wallH + ridgeH + 0.18, 0);
              g.add(vent);
            }

            g.add(body, roof, band, triE, triW, doorE, doorN);
            return g;
          }

          // --- APC1: Air Pollution Control System (EAST riverside wall of B8!) ---
          function buildAPC1(data) {
            const g = new THREE.Group();
            g.position.set(data.x, 0, data.z);
            const coolingMat = new THREE.MeshStandardMaterial({ color: 0xe5e7eb, roughness: 0.42, metalness: 0.25 });
            const bagMat = new THREE.MeshStandardMaterial({ color: 0x475569, roughness: 0.5, metalness: 0.55 });
            const ssMat = new THREE.MeshStandardMaterial({ color: 0xcbd5e1, roughness: 0.3, metalness: 0.72 });

            const base = new THREE.Mesh(new THREE.BoxGeometry(data.w, 0.2, data.d), concreteMat);
            base.position.y = 0.1;
            g.add(base);

            // North side: White cylindrical cooling tower / wet scrubber tank (seen bottom-left of image_875ad9.jpg!)
            const towerBase = new THREE.Mesh(new THREE.CylinderGeometry(1.65, 1.75, 2.2, 20), coolingMat);
            towerBase.position.set(0.6, 1.3, -4.6);
            const towerRim = new THREE.Mesh(new THREE.CylinderGeometry(1.9, 1.6, 1.1, 20), coolingMat);
            towerRim.position.set(0.6, 2.85, -4.6);
            const fanGrate = new THREE.Mesh(new THREE.CircleGeometry(1.5, 16), darkSteelMat);
            fanGrate.rotation.x = -Math.PI / 2; fanGrate.position.set(0.6, 3.42, -4.6);
            g.add(towerBase, towerRim, fanGrate);

            // Center stainless vertical stack & manifold pipe into B8 East wall (local x = -5.0)
            const midStack = new THREE.Mesh(new THREE.CylinderGeometry(0.32, 0.35, 8.6, 12), ssMat);
            midStack.position.set(0.8, 4.5, -1.0);
            const midDuct = new THREE.Mesh(new THREE.CylinderGeometry(0.32, 0.32, 5.8, 10), ssMat);
            midDuct.rotation.z = Math.PI / 2; midDuct.position.set(-2.1, 2.8, -1.0);
            g.add(midStack, midDuct);

            // South side: Large Baghouse / Dust Collector box + hopper + tall exhaust stack (seen far-left of image_882cb8.jpg!)
            const baghouse = new THREE.Mesh(new THREE.BoxGeometry(3.8, 4.2, 4.8), bagMat);
            baghouse.position.set(0.4, 3.6, 3.6);
            const hopper = new THREE.Mesh(new THREE.ConeGeometry(2.1, 1.8, 4), darkSteelMat);
            hopper.rotation.x = Math.PI; hopper.rotation.y = Math.PI / 4;
            hopper.position.set(0.4, 0.9, 3.6);
            const ductB = new THREE.Mesh(new THREE.CylinderGeometry(0.48, 0.48, 5.8, 10), ssMat);
            ductB.rotation.z = Math.PI / 2; ductB.position.set(-2.2, 5.2, 3.6);
            const tallStack = new THREE.Mesh(new THREE.CylinderGeometry(0.45, 0.56, 11.4, 14), ssMat);
            tallStack.position.set(2.4, 5.8, 5.8);
            const pipeC = new THREE.Mesh(new THREE.CylinderGeometry(0.28, 0.28, 4.6, 8), ssMat);
            pipeC.rotation.z = Math.PI / 2; pipeC.position.set(-2.4, 2.1, -4.6);
            g.add(baghouse, hopper, ductB, tallStack, pipeC);

            return g;
          }

          // Instantiate all buildings & utility systems
          MAP_LAYOUT.buildings.forEach((b) => {
            let group;
            if (b.id === 'B1') group = buildB1(b);
            else if (b.id === 'B2') group = buildB2(b);
            else if (b.id === 'WWT1') group = buildWWT1(b);
            else if (b.id === 'B7') group = buildB7(b);
            else if (b.id === 'WWT2') group = buildWWT2(b);
            else if (b.id === 'B8') group = buildB8(b);
            else if (b.id === 'APC1') group = buildAPC1(b);
            else {
              group = createGabledBlock(b, {
                vents: b.id === 'B9' ? 4 : 2,
                ridgeH: b.id === 'B4' ? 1.0 : 2.1,
                roofMat: darkWeatheredRoofMat,
              });
            }
            registerBuilding(b, group);
          });

          // =========================================================================
          // 6. RANDOMIZED TREES ON GUARANTEED EMPTY GROUND (OBB CLEARANCE)
          // =========================================================================
          const placedTrees = [];
          const trunkMat = new THREE.MeshStandardMaterial({ color: 0x5c4033, roughness: 0.92 });
          const foliageColors = [0x2e7d32, 0x388e3c, 0x43a047, 0x1b5e20];

          function isFreeForTree(tx, tz, radius) {
            const box = { x: tx, z: tz, w: radius * 2, d: radius * 2, rotY: 0 };
            for (const b of MAP_LAYOUT.buildings) if (obbSignedGap(box, b) < 1.2) return false;
            for (const r of MAP_LAYOUT.roads) if (obbSignedGap(box, r) < 1.0) return false;
            for (const p of MAP_LAYOUT.pads) if (obbSignedGap(box, p) < 0.8) return false;
            for (const t of placedTrees) if (Math.hypot(t.x - tx, t.z - tz) < 4.2) return false;
            return true;
          }

          // Deterministic PRNG so layout looks tidy & repeatable every reload
          let seed = 4219;
          function rand() {
            seed = (seed * 16807) % 2147483647;
            return (seed - 1) / 2147483646;
          }

          let attempts = 0;
          while (placedTrees.length < 78 && attempts < 2200) {
            attempts++;
            const tx = -76 + rand() * 134;
            const tz = -108 + rand() * 216;
            const rad = 1.6 + rand() * 1.4;
            if (tx > 55.2 && tx < 62.5) continue;
            if (!isFreeForTree(tx, tz, rad)) continue;

            const h = 3.2 + rand() * 3.0;
            const tree = new THREE.Group();
            tree.position.set(tx, 0, tz);
            const trunk = new THREE.Mesh(new THREE.CylinderGeometry(0.18, 0.28, h * 0.55, 6), trunkMat);
            trunk.position.y = h * 0.275;
            trunk.castShadow = true;
            const crown = new THREE.Mesh(
              new THREE.DodecahedronGeometry(rad, 1),
              new THREE.MeshStandardMaterial({ color: foliageColors[placedTrees.length % foliageColors.length], roughness: 0.85 })
            );
            crown.position.y = h * 0.65 + rad * 0.35;
            crown.scale.y = 0.85;
            crown.castShadow = true;
            crown.receiveShadow = true;
            tree.add(trunk, crown);
            scene.add(tree);
            placedTrees.push({ x: tx, z: tz });
          }

          // =========================================================================
          // 7. SIDEBAR DIRECTORY, SEARCH, FILTER & BUILDING SELECTION
          // =========================================================================
          const listEl = document.getElementById('building-list');
          const searchInput = document.getElementById('search-input');
          const infoCard = document.getElementById('info-card');
          let currentZone = 'all';
          let selectedId = null;
          let camAnim = null;

          function flyCameraTo(endPos, endTarget) {
            camAnim = {
              t: 0,
              startPos: camera.position.clone(),
              startTarget: controls.target.clone(),
              endPos: endPos.clone(),
              endTarget: endTarget.clone(),
            };
          }

          function focusBuilding(b) {
            const target = new THREE.Vector3(b.x, Math.max(2, b.h * 0.4), b.z);
            const [ox, oy, oz] = b.camOffset || [35, 28, 40];
            flyCameraTo(new THREE.Vector3(b.x + ox, oy, b.z + oz), target);
          }

          function renderList() {
            const q = (searchInput.value || '').trim().toLowerCase();
            listEl.innerHTML = '';
            MAP_LAYOUT.buildings.forEach((b) => {
              if (currentZone !== 'all' && b.zone !== currentZone) return;
              if (q && !(b.id.toLowerCase().includes(q) || b.name.toLowerCase().includes(q) || b.thName.toLowerCase().includes(q))) return;

              const btn = document.createElement('button');
              btn.className = 'b-item' + (b.id === selectedId ? ' selected' : '');
              btn.innerHTML = `
                <div class="b-swatch" style="background:${b.color}">${b.id}</div>
                <div class="b-meta">
                  <div class="b-name">${b.name}</div>
                  <div class="b-sub">${b.thName} · ${b.w}×${b.d} ม.</div>
                </div>
              `;
              btn.addEventListener('click', () => {
                selectBuilding(b.id, true);
                if (window.innerWidth < 768) {
                  document.getElementById('sidebar').classList.add('collapsed');
                }
              });
              listEl.appendChild(btn);
            });
          }

          function selectBuilding(id, shouldFly) {
            const b = MAP_LAYOUT.buildings.find((item) => item.id === id);
            if (!b) return;
            selectedId = id;
            renderList();

            document.getElementById('info-badge').textContent = b.id;
            document.getElementById('info-badge').style.background = b.color;
            document.getElementById('info-title').textContent = b.name;
            document.getElementById('info-th').textContent = b.thName;
            document.getElementById('info-size').textContent = `${b.w} × ${b.d} ม.`;
            document.getElementById('info-height').textContent = `${b.h.toFixed(1)} ม.`;
            document.getElementById('info-area').textContent = `${Math.round(b.w * b.d).toLocaleString()} ตร.ม.`;
            document.getElementById('info-desc').textContent = b.desc;
            infoCard.classList.add('visible');

            if (shouldFly) focusBuilding(b);
          }

          document.getElementById('info-close').addEventListener('click', () => {
            infoCard.classList.remove('visible');
            selectedId = null;
            renderList();
          });

          document.getElementById('info-focus').addEventListener('click', () => {
            const b = MAP_LAYOUT.buildings.find((item) => item.id === selectedId);
            if (b) focusBuilding(b);
          });

          searchInput.addEventListener('input', renderList);
          document.querySelectorAll('#filter-chips .chip').forEach((chip) => {
            chip.addEventListener('click', () => {
              currentZone = chip.dataset.zone;
              document.querySelectorAll('#filter-chips .chip').forEach((c) => c.classList.toggle('active', c === chip));
              renderList();
            });
          });

          // Sidebar toggle buttons
          const sidebarEl = document.getElementById('sidebar');
          document.getElementById('btn-sidebar').addEventListener('click', () => sidebarEl.classList.toggle('collapsed'));
          document.getElementById('sidebar-close').addEventListener('click', () => sidebarEl.classList.add('collapsed'));
          if (window.innerWidth < 768) sidebarEl.classList.add('collapsed');

          renderList();

          // =========================================================================
          // 8. CAMERA PRESETS, TIME-OF-DAY LIGHTING & TOOLBAR CONTROLS
          // =========================================================================
          const camPresets = {
            // SE Drone Hero Shot matching image_875ad9.jpg!
            iso:  { pos: new THREE.Vector3(106, 48, 92),   target: new THREE.Vector3(20, 4, 16) },
            top:  { pos: new THREE.Vector3(4, 275, 8),     target: new THREE.Vector3(4, 0, 0) },
            // East River Panorama looking straight West matching image_882cb8.jpg!
            east: { pos: new THREE.Vector3(156, 36, 8),    target: new THREE.Vector3(22, 6, 8) },
            // NW Drone View over B1 looking SE across B2/R3 matching image_88fe5a.jpg!
            west: { pos: new THREE.Vector3(-42, 44, -62),  target: new THREE.Vector3(24, 5, 22) },
          };

          document.querySelectorAll('[data-cam]').forEach((btn) => {
            btn.addEventListener('click', () => {
              const preset = camPresets[btn.dataset.cam];
              if (!preset) return;
              document.querySelectorAll('[data-cam]').forEach((b) => b.classList.remove('active'));
              btn.classList.add('active');
              flyCameraTo(preset.pos, preset.target);
            });
          });

          const timeModes = [
            { label: '☀️ กลางวัน', bg: 0xcbdbe6, fog: 0xcbdbe6, sunColor: 0xfffaf0, sunInt: 1.38, sunPos: [95, 130, 68], hemiSky: 0xf3f7fa, hemiGround: 0x5c645a, hemiInt: 0.85, winEmissive: 0.06, lampEmissive: 0.14, waterColor: 0x626756 },
            { label: '🌅 เย็น', bg: 0xebb48e, fog: 0xe8a87c, sunColor: 0xffb36b, sunInt: 1.3, sunPos: [-120, 42, 70], hemiSky: 0xffd7b5, hemiGround: 0x3b3340, hemiInt: 0.55, winEmissive: 0.48, lampEmissive: 0.85, waterColor: 0x4c483d },
            { label: '🌙 กลางคืน', bg: 0x0b1220, fog: 0x0b1220, sunColor: 0x93c5fd, sunInt: 0.35, sunPos: [-65, 110, -60], hemiSky: 0x1e293b, hemiGround: 0x0f172a, hemiInt: 0.45, winEmissive: 1.15, lampEmissive: 2.2, waterColor: 0x16202a },
          ];
          let timeIdx = 0;

          document.getElementById('btn-time').addEventListener('click', (e) => {
            timeIdx = (timeIdx + 1) % timeModes.length;
            const m = timeModes[timeIdx];
            e.currentTarget.textContent = m.label;
            scene.background.setHex(m.bg);
            scene.fog.color.setHex(m.fog);
            sunLight.color.setHex(m.sunColor);
            sunLight.intensity = m.sunInt;
            sunLight.position.set(m.sunPos[0], m.sunPos[1], m.sunPos[2]);
            hemiLight.color.setHex(m.hemiSky);
            hemiLight.groundColor.setHex(m.hemiGround);
            hemiLight.intensity = m.hemiInt;
            windowMat.emissiveIntensity = m.winEmissive;
            lampBulbMat.emissiveIntensity = m.lampEmissive;
            waterMat.color.setHex(m.waterColor);
          });

          document.getElementById('btn-labels').addEventListener('click', (e) => {
            labelsVisible = !labelsVisible;
            e.currentTarget.classList.toggle('active', labelsVisible);
            labelsLayer.style.display = labelsVisible ? 'block' : 'none';
          });

          document.getElementById('btn-grid').addEventListener('click', (e) => {
            gridHelper.visible = !gridHelper.visible;
            e.currentTarget.classList.toggle('active', gridHelper.visible);
          });

          // Distance Measurement Tool (2-point raycast)
          let measureMode = false;
          let measurePts = [];
          const measureGroup = new THREE.Group();
          scene.add(measureGroup);
          const measureStatus = document.getElementById('measure-status');

          function clearMeasure() {
            measurePts = [];
            while (measureGroup.children.length) measureGroup.remove(measureGroup.children[0]);
          }

          document.getElementById('btn-measure').addEventListener('click', (e) => {
            measureMode = !measureMode;
            e.currentTarget.classList.toggle('active', measureMode);
            clearMeasure();
            measureStatus.style.display = measureMode ? 'block' : 'none';
            measureStatus.textContent = 'โหมดวัดระยะ: คลิกจุดที่ 1 บนพื้น';
          });

          const raycaster = new THREE.Raycaster();
          const pointer = new THREE.Vector2();
          const groundPlane = new THREE.Plane(new THREE.Vector3(0, 1, 0), 0);
          let downPos = { x: 0, y: 0 };

          renderer.domElement.addEventListener('pointerdown', (e) => {
            downPos = { x: e.clientX, y: e.clientY };
          });

          renderer.domElement.addEventListener('pointerup', (e) => {
            if (Math.hypot(e.clientX - downPos.x, e.clientY - downPos.y) > 5) return;
            pointer.x = (e.clientX / window.innerWidth) * 2 - 1;
            pointer.y = -(e.clientY / window.innerHeight) * 2 + 1;
            raycaster.setFromCamera(pointer, camera);

            if (measureMode) {
              const hitPt = new THREE.Vector3();
              if (raycaster.ray.intersectPlane(groundPlane, hitPt)) {
                if (measurePts.length >= 2) clearMeasure();
                hitPt.y = 0.35;
                measurePts.push(hitPt.clone());

                const pin = new THREE.Mesh(
                  new THREE.SphereGeometry(0.55, 12, 12),
                  new THREE.MeshBasicMaterial({ color: 0xf59e0b })
                );
                pin.position.copy(hitPt);
                measureGroup.add(pin);

                if (measurePts.length === 1) {
                  measureStatus.textContent = 'โหมดวัดระยะ: คลิกจุดที่ 2 บนพื้น';
                } else if (measurePts.length === 2) {
                  const dist = measurePts[0].distanceTo(measurePts[1]);
                  const line = new THREE.Line(
                    new THREE.BufferGeometry().setFromPoints(measurePts),
                    new THREE.LineBasicMaterial({ color: 0xfacc15 })
                  );
                  measureGroup.add(line);
                  measureStatus.innerHTML = `ระยะทาง: <strong>${dist.toFixed(2)} เมตร</strong> (คลิกใหม่เพื่อวัดซ้ำ)`;
                }
              }
            } else {
              const hits = raycaster.intersectObjects(interactiveMeshes, false);
              if (hits.length > 0 && hits[0].object.userData.buildingId) {
                selectBuilding(hits[0].object.userData.buildingId, false);
              }
            }
          });

          // =========================================================================
          // 9. QA OVERLAP AUDIT MODAL & SHARE/EXPORT STANDALONE index.html
          // =========================================================================
          const qaBtn = document.getElementById('btn-qa');
          if (auditResult.totalIssues === 0) {
            qaBtn.classList.remove('has-error');
            qaBtn.textContent = '✅ QA เรขาคณิต: 0 ปัญหา';
          } else {
            qaBtn.classList.add('has-error');
            qaBtn.textContent = `⚠️ QA เรขาคณิต: ${auditResult.totalIssues} ปัญหา`;
          }

          const bOverlapHtml = auditResult.buildingOverlaps.length
            ? auditResult.buildingOverlaps.map((i) => `<li><code>${i.a}</code> ชนกับ <code>${i.b}</code> (ซ้อนทับ ${i.overlap} ม.)</li>`).join('')
            : '<li style="color:#6ee7b7;">✅ ไม่พบอาคารหรือระบบสาธารณูปโภคซ้อนทับกัน</li>';

          const roadGapHtml = auditResult.roadClearanceIssues.length
            ? auditResult.roadClearanceIssues.map((i) => `<li><code>${i.building}</code> ชิดถนน <code>${i.road}</code> (gap ${i.gap} ม.)</li>`).join('')
            : `<li style="color:#6ee7b7;">✅ ทุกอาคารห่างจากขอบถนน ≥ ${MIN_ROAD_GAP.toFixed(2)} ม. (ระยะน้อยสุดจริง <strong>${auditResult.minRoadGap.toFixed(2)} ม.</strong>)</li>`;

          const padRoadHtml = auditResult.padRoadOverlaps.length
            ? auditResult.padRoadOverlaps.map((i) => `<li>ลาน <code>${i.pad}</code> ทับถนน <code>${i.road}</code> (ซ้อนทับ ${i.overlap} ม.)</li>`).join('')
            : '<li style="color:#6ee7b7;">✅ แผ่นพื้น/ลานจอดรถทั้งหมดไม่ทับเลนถนน</li>';

          document.getElementById('qa-tab-report').innerHTML = `
            <div class="qa-summary">
              <div class="qa-box"><div class="qa-num ${auditResult.totalIssues ? 'err' : ''}">${auditResult.totalIssues}</div><div class="qa-lbl">ปัญหาทั้งหมด</div></div>
              <div class="qa-box"><div class="qa-num ${auditResult.buildingOverlaps.length ? 'err' : ''}">${auditResult.buildingOverlaps.length}</div><div class="qa-lbl">อาคารซ้อนทับกัน</div></div>
              <div class="qa-box"><div class="qa-num ${auditResult.roadClearanceIssues.length ? 'err' : ''}">${auditResult.roadClearanceIssues.length}</div><div class="qa-lbl">ชิดถนน (&lt; 0.3 ม.)</div></div>
              <div class="qa-box"><div class="qa-num ${auditResult.padRoadOverlaps.length ? 'err' : ''}">${auditResult.padRoadOverlaps.length}</div><div class="qa-lbl">ลานจอดทับถนน</div></div>
            </div>
            <div class="step-card" style="margin-top:10px;">
              <div style="font-weight:600;margin-bottom:6px;">สรุปผลการตรวจ (อาคาร ${MAP_LAYOUT.buildings.length} · ถนน ${MAP_LAYOUT.roads.length} · ลาน ${MAP_LAYOUT.pads.length} · ต้นไม้สุ่มวาง ${placedTrees.length} ต้น)</div>
              <ul style="padding-left:18px;display:flex;flex-direction:column;gap:4px;">
                ${bOverlapHtml}
                ${roadGapHtml}
                ${padRoadHtml}
              </ul>
            </div>
          `;

          const standaloneScript = [
            '// tools/check-map-overlaps.mjs',
            '// Usage: node tools/check-map-overlaps.mjs',
            'import { MAP_LAYOUT } from "../map-layout.mjs";',
            '',
            'const MIN_ROAD_GAP = 0.3;',
            '',
            'function getOBBCorners(box) {',
            '  const hw = box.w / 2, hd = box.d / 2;',
            '  const c = Math.cos(box.rotY || 0), s = Math.sin(box.rotY || 0);',
            '  return [[-hw,-hd],[hw,-hd],[hw,hd],[-hw,hd]].map(([lx,lz]) => ({',
            '    x: box.x + lx * c + lz * s,',
            '    z: box.z - lx * s + lz * c,',
            '  }));',
            '}',
            '',
            'function obbSignedGap(a, b) {',
            '  const ca = getOBBCorners(a), cb = getOBBCorners(b);',
            '  const axes = [];',
            '  for (const list of [ca, cb]) {',
            '    for (let i = 0; i < 4; i++) {',
            '      const p1 = list[i], p2 = list[(i + 1) % 4];',
            '      const ex = p2.x - p1.x, ez = p2.z - p1.z;',
            '      const len = Math.hypot(ex, ez) || 1;',
            '      axes.push({ x: -ez / len, z: ex / len });',
            '    }',
            '  }',
            '  let maxSep = -Infinity;',
            '  for (const ax of axes) {',
            '    const proj = (pts) => {',
            '      let min = Infinity, max = -Infinity;',
            '      for (const p of pts) { const v = p.x * ax.x + p.z * ax.z; if (v < min) min = v; if (v > max) max = v; }',
            '      return { min, max };',
            '    };',
            '    const pa = proj(ca), pb = proj(cb);',
            '    maxSep = Math.max(maxSep, pb.min - pa.max, pa.min - pb.max);',
            '  }',
            '  return maxSep;',
            '}',
            '',
            'const issues = [];',
            'for (let i = 0; i < MAP_LAYOUT.buildings.length; i++) {',
            '  for (let j = i + 1; j < MAP_LAYOUT.buildings.length; j++) {',
            '    const gap = obbSignedGap(MAP_LAYOUT.buildings[i], MAP_LAYOUT.buildings[j]);',
            '    if (gap < -0.001) issues.push(`OVERLAP ${MAP_LAYOUT.buildings[i].id} <-> ${MAP_LAYOUT.buildings[j].id}`);',
            '  }',
            '}',
            'for (const b of MAP_LAYOUT.buildings) {',
            '  for (const r of MAP_LAYOUT.roads) {',
            '    const gap = obbSignedGap(b, r);',
            '    if (gap < MIN_ROAD_GAP - 0.001) issues.push(`ROAD_GAP ${b.id} <-> ${r.id} (${gap.toFixed(2)}m)`);',
            '  }',
            '}',
            'for (const p of MAP_LAYOUT.pads) {',
            '  for (const r of MAP_LAYOUT.roads) {',
            '    const gap = obbSignedGap(p, r);',
            '    if (gap < -0.001) issues.push(`PAD_ON_ROAD ${p.id} <-> ${r.id}`);',
            '  }',
            '}',
            'console.log(`Result: ${issues.length} issue(s)`);',
            'if (issues.length) { issues.forEach((m) => console.error(" - " + m)); process.exit(1); }',
          ].join('\n');

          document.getElementById('qa-script-code').textContent = standaloneScript;

          const qaModal = document.getElementById('qa-modal');
          qaBtn.addEventListener('click', () => qaModal.classList.add('open'));
          document.getElementById('qa-close').addEventListener('click', () => qaModal.classList.remove('open'));
          qaModal.addEventListener('click', (e) => { if (e.target === qaModal) qaModal.classList.remove('open'); });

          document.querySelectorAll('.tab-btn').forEach((tabBtn) => {
            tabBtn.addEventListener('click', () => {
              const target = tabBtn.dataset.tab;
              document.querySelectorAll('.tab-btn').forEach((b) => b.classList.toggle('active', b === tabBtn));
              document.getElementById('qa-tab-report').style.display = target === 'report' ? 'block' : 'none';
              document.getElementById('qa-tab-script').style.display = target === 'script' ? 'block' : 'none';
            });
          });

          function copyTextSafe(text) {
            return new Promise((resolve, reject) => {
              try {
                const ta = document.createElement('textarea');
                ta.value = text;
                ta.setAttribute('readonly', '');
                ta.style.position = 'fixed';
                ta.style.top = '-9999px';
                ta.style.opacity = '0';
                document.body.appendChild(ta);
                ta.select();
                const ok = document.execCommand('copy');
                document.body.removeChild(ta);
                if (ok) { resolve(true); return; }
              } catch (_) {}
              if (navigator.clipboard && navigator.clipboard.writeText) {
                navigator.clipboard.writeText(text).then(() => resolve(true)).catch(reject);
              } else {
                reject(new Error('Clipboard unavailable'));
              }
            });
          }

          document.getElementById('btn-copy-script').addEventListener('click', async (e) => {
            const btn = e.currentTarget;
            try {
              await copyTextSafe(standaloneScript);
              btn.textContent = '✅ คัดลอกแล้ว';
              setTimeout(() => (btn.textContent = '📋 คัดลอกสคริปต์'), 1800);
            } catch (_) {
              btn.textContent = 'กด Ctrl+C เพื่อคัดลอก';
            }
          });

          function buildCleanExportHtml() {
            const clone = document.documentElement.cloneNode(true);
            ['canvas-container', 'labels-layer', 'building-list', 'qa-tab-report', 'qa-script-code'].forEach((id) => {
              const el = clone.querySelector('#' + id);
              if (el) el.innerHTML = '';
            });
            clone.querySelector('#info-card')?.classList.remove('visible');
            clone.querySelector('#qa-modal')?.classList.remove('open');
            clone.querySelector('#deploy-modal')?.classList.remove('open');
            clone.querySelector('#sidebar')?.classList.remove('collapsed');
            const mEl = clone.querySelector('#measure-status');
            if (mEl) { mEl.style.display = 'none'; mEl.textContent = 'โหมดวัดระยะ: คลิกจุดที่ 1 บนพื้น'; }
            const fbEl = clone.querySelector('#deploy-feedback');
            if (fbEl) { fbEl.style.display = 'none'; fbEl.textContent = ''; }
            const errEl = clone.querySelector('#error-banner');
            if (errEl) errEl.style.display = 'none';
            const lblEl = clone.querySelector('#labels-layer');
            if (lblEl) lblEl.style.display = 'block';
            return '<!DOCTYPE html>\n' + clone.outerHTML;
          }

          const deployModal = document.getElementById('deploy-modal');
          const deployFeedback = document.getElementById('deploy-feedback');

          function showDeployFeedback(msg, isError) {
            deployFeedback.style.display = 'block';
            deployFeedback.textContent = msg;
            deployFeedback.style.background = isError ? 'rgba(239,68,68,0.16)' : 'rgba(16,185,129,0.14)';
            deployFeedback.style.borderColor = isError ? 'rgba(239,68,68,0.5)' : 'rgba(16,185,129,0.45)';
            deployFeedback.style.color = isError ? '#fecaca' : '#a7f3d0';
          }

          document.getElementById('btn-deploy').addEventListener('click', () => {
            deployFeedback.style.display = 'none';
            deployModal.classList.add('open');
          });
          document.getElementById('deploy-close').addEventListener('click', () => deployModal.classList.remove('open'));
          deployModal.addEventListener('click', (e) => { if (e.target === deployModal) deployModal.classList.remove('open'); });

          document.getElementById('btn-download-html').addEventListener('click', () => {
            try {
              const html = buildCleanExportHtml();
              const blob = new Blob([html], { type: 'text/html;charset=utf-8' });
              const url = URL.createObjectURL(blob);
              const a = document.createElement('a');
              a.href = url;
              a.download = 'index.html';
              document.body.appendChild(a);
              a.click();
              document.body.removeChild(a);
              setTimeout(() => URL.revokeObjectURL(url), 1500);
              showDeployFeedback('✅ ดาวน์โหลดไฟล์ index.html เรียบร้อยแล้ว นำไปใส่โฟลเดอร์แล้วลากวางที่ app.netlify.com/drop ได้ทันที', false);
            } catch (_) {
              showDeployFeedback('ไม่สามารถดาวน์โหลดในกรอบ Preview นี้ได้ กรุณากด "คัดลอกโค้ด HTML ทั้งหมด" แทน', true);
            }
          });

          document.getElementById('btn-copy-full-html').addEventListener('click', async () => {
            try {
              const html = buildCleanExportHtml();
              await copyTextSafe(html);
              showDeployFeedback('✅ คัดลอกโค้ด HTML ทั้งหมดแล้ว วางลงโปรแกรมแก้ไขข้อความแล้วบันทึกเป็นชื่อ index.html', false);
            } catch (_) {
              showDeployFeedback('คัดลอกไม่สำเร็จ กรุณาคัดลอกโค้ดจากหน้าต่าง Editor ด้านขวาแล้วบันทึกเป็น index.html', true);
            }
          });

          // =========================================================================
          // 10. ANIMATION LOOP & RESIZE HANDLER
          // =========================================================================
          const clock = new THREE.Clock();
          const projVec = new THREE.Vector3();

          function animate() {
            requestAnimationFrame(animate);
            const dt = clock.getDelta();
            const elapsed = clock.getElapsedTime();

            // Gentle ripple animation on East canal
            const posAttr = waterGeo.attributes.position;
            for (let i = 0; i < posAttr.count; i++) {
              const x = posAttr.getX(i);
              const z = posAttr.getZ(i);
              posAttr.setY(i, waterBaseY[i] + Math.sin(z * 0.14 + elapsed * 1.6) * 0.08 + Math.cos(x * 0.25 + elapsed * 1.2) * 0.05);
            }
            posAttr.needsUpdate = true;

            // Smooth fly-to camera transition
            if (camAnim) {
              camAnim.t = Math.min(1, camAnim.t + dt * 2.2);
              const ease = 1 - Math.pow(1 - camAnim.t, 3);
              camera.position.lerpVectors(camAnim.startPos, camAnim.endPos, ease);
              controls.target.lerpVectors(camAnim.startTarget, camAnim.endTarget, ease);
              if (camAnim.t >= 1) camAnim = null;
            }

            controls.update();
            renderer.render(scene, camera);

            // Project 3D label coordinates onto 2D viewport
            if (labelsVisible) {
              const w = window.innerWidth;
              const h = window.innerHeight;
              labelElements.forEach(({ el, pos }) => {
                projVec.copy(pos).project(camera);
                if (projVec.z > 1) {
                  el.style.display = 'none';
                } else {
                  el.style.display = 'flex';
                  el.style.left = `${(projVec.x * 0.5 + 0.5) * w}px`;
                  el.style.top = `${(-projVec.y * 0.5 + 0.5) * h}px`;
                }
              });
            }
          }

          window.addEventListener('resize', () => {
            camera.aspect = window.innerWidth / window.innerHeight;
            camera.updateProjectionMatrix();
            renderer.setSize(window.innerWidth, window.innerHeight);
          });

          animate();
        } catch (err) {
          showFatalError(err && err.message ? err.message : String(err));
          console.error(err);
        }
      }

      if (document.readyState === 'complete') {
        initApp();
      } else {
        window.addEventListener('load', initApp);
      }
    })();
  </script>

</body></html>