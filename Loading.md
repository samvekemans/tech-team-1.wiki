Lazy loading is het inladen van alleen de foto's die op het scherm staan. De foto's die buiten het zichtveld vallen worden pas geladen, nadat je ernaar toe scrollt.

Door het later inladen van de foto's wordt de website sneller in gebruik. Dit verbeterd dus de prestatie van de website, doordat het sneller in zijn werking gaat.

Lazy loadig kun je toepassen op drie manieren. 
1. javascript events

2. de interaction observer API

3. De tag loading 

Ik heb gekozen voor de eerste manier, omdat de andere twee niet werken op alle browsers en je hiervoor een fallback moet maken, door de eerste manier weer te gebruiken. Dit is dus extra code wat de pc moet doornemen wat de prestatie van de site juist weer verminderd.

```js
document.addEventListener('DOMContentLoaded', () => {
  const images = document.querySelectorAll('img.lazy');
  let lazyloadThrottleTimeout;

  function lazyload() {
    if (lazyloadThrottleTimeout) {
      clearTimeout(lazyloadThrottleTimeout);
    }

    lazyloadThrottleTimeout = setTimeout(() => {
      const scrollTop = window.pageYOffset;
      images.forEach((img) => {
        if (img.offsetTop < window.innerHeight + scrollTop) {
          img.src = img.dataset.src;
          img.classList.remove('lazy');
        }
      });
      if (images.length === 0) {
        document.removeEventListener('scroll', lazyload);
        window.removeEventListener('resize', lazyload);
        window.removeEventListener('orientationChange', lazyload);
      }
    }, 20);
  }

  document.addEventListener('scroll', lazyload);
  window.addEventListener('resize', lazyload);
  window.addEventListener('orientationChange', lazyload);
});
```

Bronnen:
- https://imagekit.io/blog/lazy-loading-images-complete-guide/#:~:text=Lazy%20Loading%20Images%20is%20a,of%20loading%20them%20up%20front.
- https://developer.mozilla.org/en-US/docs/Web/Performance/Lazy_loading