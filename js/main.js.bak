(() => {
  'use strict';
  const header = document.querySelector('.site-header');
  const menuButton = document.querySelector('.menu-toggle');
  const menu = document.querySelector('.nav-links');
  const setHeader = () => header && header.classList.toggle('scrolled', scrollY > 24);
  setHeader(); addEventListener('scroll', setHeader, {passive:true});
  if (menuButton) menuButton.addEventListener('click', () => {
    const open = header.classList.toggle('menu-active');
    document.body.classList.toggle('menu-open', open);
    menuButton.setAttribute('aria-expanded', String(open));
  });
  menu?.addEventListener('click', e => { if (e.target.closest('a') && header.classList.contains('menu-active')) menuButton.click(); });

  const observer = 'IntersectionObserver' in window ? new IntersectionObserver(entries => entries.forEach(entry => {
    if (entry.isIntersecting) {
      entry.target.classList.add('visible', 'active');
      observer.unobserve(entry.target);
    }
  }), {threshold:.12}) : null;
  document.querySelectorAll('.reveal, .reveal-left, .reveal-right, .reveal-scale').forEach(el =>
    observer ? observer.observe(el) : el.classList.add('visible', 'active')
  );

  document.querySelectorAll('[data-filter-controls]').forEach(controls => {
    const group = controls.dataset.filterControls;
    const grid = document.querySelector(`[data-filter-grid="${group}"]`);
    if (!grid) return;
    controls.querySelectorAll('.filter-btn').forEach(button => button.addEventListener('click', () => {
      controls.querySelectorAll('.filter-btn').forEach(b => {
        b.classList.remove('active'); b.setAttribute('aria-pressed', 'false');
      });
      button.classList.add('active'); button.setAttribute('aria-pressed', 'true');
      const filter = button.dataset.filter;
      grid.querySelectorAll('[data-type], [data-brand], [data-category]').forEach(card => {
        const values = [card.dataset.type, card.dataset.brand, card.dataset.category];
        card.hidden = filter !== 'all' && !values.includes(filter);
      });
    }));
  });

  // Backward-compatible filters for catalog pages built before grouped controls.
  document.querySelectorAll('.filters:not([data-filter-controls])').forEach(controls => {
    const grid = controls.nextElementSibling;
    if (!grid) return;
    controls.querySelectorAll('.filter-btn').forEach(button => button.addEventListener('click', () => {
      controls.querySelectorAll('.filter-btn').forEach(b => b.classList.remove('active'));
      button.classList.add('active');
      const filter = button.dataset.filter;
      grid.querySelectorAll('[data-brand][data-category]').forEach(card => {
        card.hidden = filter !== 'all' && card.dataset.brand !== filter && card.dataset.category !== filter;
      });
    }));
  });

  const catalogButtons = document.querySelectorAll('[data-catalog-filter]');
  const catalogGrid = document.querySelector('[data-catalog-grid]');
  catalogButtons.forEach(button => button.addEventListener('click', () => {
    catalogButtons.forEach(b => b.classList.remove('active'));
    button.classList.add('active');
    const category = button.dataset.catalogFilter;
    catalogGrid?.querySelectorAll('[data-category]').forEach(card => {
      card.hidden = card.dataset.category !== category;
    });
  }));

  let translations = {};
let titleTranslations = {};
  
  const textNodes = [];
  const walker = document.createTreeWalker(document.body, NodeFilter.SHOW_TEXT, {
    acceptNode(node) {
      return node.parentElement && !node.parentElement.closest('script,style') && node.nodeValue.trim()
        ? NodeFilter.FILTER_ACCEPT : NodeFilter.FILTER_REJECT;
    }
  });
  while (walker.nextNode()) {
    const node = walker.currentNode;
    node._englishText = node.nodeValue.trim();
    textNodes.push(node);
  }
  const englishTitle = document.title;

  const applyLanguage = language => {
    const arabic = language === 'ar';
    document.documentElement.lang = arabic ? 'ar' : 'en';
    document.documentElement.dir = arabic ? 'rtl' : 'ltr';
    textNodes.forEach(node => {
      const original = node._englishText;
      const leading = node.nodeValue.match(/^\s*/)?.[0] || '';
      const trailing = node.nodeValue.match(/\s*$/)?.[0] || '';
      node.nodeValue = leading + (arabic ? (translations[original] || original) : original) + trailing;
    });
    document.querySelectorAll('[data-en][data-ar]').forEach(el => {
      el.textContent = arabic ? el.dataset.ar : el.dataset.en;
    });
    document.title = arabic ? (titleTranslations[englishTitle] || englishTitle) : englishTitle;
    document.querySelectorAll('.lang').forEach(button => button.textContent = arabic ? 'EN' : 'AR');
    document.querySelectorAll('a[href]').forEach(link => {
      if (!link.dataset.languageHref) link.dataset.languageHref = link.getAttribute('href');
      const originalHref = link.dataset.languageHref;
      if (!originalHref || !originalHref.includes('.html')) return;
      if (!arabic) { link.setAttribute('href', originalHref); return; }
      const [pathAndQuery, hash = ''] = originalHref.split('#');
      const cleanPath = pathAndQuery.replace(/([?&])lang=(?:ar|en)(&|$)/, '$1').replace(/[?&]$/, '');
      const separator = cleanPath.includes('?') ? '&' : '?';
      link.setAttribute('href', `${cleanPath}${separator}lang=ar${hash ? `#${hash}` : ''}`);
    });
    try { localStorage.setItem('amc-language', arabic ? 'ar' : 'en'); } catch (_) {}
  };

  const VALID_LANGS = ['en', 'ar'];
  const pickLang = value => (VALID_LANGS.includes(value) ? value : 'en');
  let savedLanguage = 'en';
  const queryLanguage = new URLSearchParams(location.search).get('lang');
  try {
    savedLanguage = pickLang(queryLanguage) !== 'en' ? pickLang(queryLanguage)
      : pickLang(localStorage.getItem('amc-language'));
  } catch (_) {
    savedLanguage = pickLang(queryLanguage);
  }
  // Translation strings live in js/i18n.json (loaded same-origin; CSP-friendly).
  // If the fetch fails (e.g. file:// preview), fall back to English gracefully.
  fetch('js/i18n.json').then(r => r.ok ? r.json() : Promise.reject(r.status))
    .then(data => {
      translations = data.translations || {};
      titleTranslations = data.titleTranslations || {};
      applyLanguage(savedLanguage);
    })
    .catch(() => { applyLanguage('en'); });
  document.querySelectorAll('.lang').forEach(button => button.addEventListener('click', () => {
    applyLanguage(document.documentElement.lang === 'ar' ? 'en' : 'ar');
  }));

  const form = document.querySelector('[data-contact-form]');
  form?.addEventListener('submit', e => {
    e.preventDefault();
    // Honeypot: silently drop bot submissions
    if (form.elements['website'] && form.elements['website'].value) return;
    // Basic server-side-independent sanity checks (real validation still needed on the backend)
    const name = form.elements['name']?.value.trim() || '';
    const email = form.elements['email']?.value.trim() || '';
    const text = form.elements['message']?.value.trim() || '';
    if (!name || name.length > 100 || !/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email) || !text || text.length > 5000) {
      const warn = form.querySelector('.form-message');
      if (warn) {
        warn.textContent = 'Please fill the required fields with valid values.';
        warn.classList.add('show');
        setTimeout(() => warn.classList.remove('show'), 6000);
      }
      return;
    }
    const message = form.querySelector('.form-message');
    message.classList.add('show'); message.setAttribute('role','status');
    form.querySelector('button[type=submit]').disabled = true;
    setTimeout(() => { message.classList.remove('show'); form.querySelector('button[type=submit]').disabled = false; }, 6000);
  });
})();
