---
# Feel free to add content and custom Front Matter to this file.
# To modify the layout, see https://jekyllrb.com/docs/themes/#overriding-theme-defaults

layout: home
title: Videos
permalink: /videos/

---



<style>
  .slideshow-container {
    max-width: 960px;
    margin: 2rem auto;
    position: relative;
    overflow: hidden;
    border-radius: 16px;
    background: #111;
    box-shadow: 0 16px 40px rgba(0, 0, 0, 0.22);
  }

  .slideshow-container .mySlides {
    display: none;
    position: relative;
    width: 100%;
    aspect-ratio: 16 / 9;
  }

  .slideshow-container .mySlides iframe {
    display: block;
    width: 100%;
    height: 100%;
    border: 0;
  }

  .slideshow-container .numbertext,
  .slideshow-container .text {
    position: absolute;
    z-index: 2;
    color: #fff;
    background: rgba(10, 10, 10, 0.72);
    border: 1px solid rgba(255, 255, 255, 0.12);
    backdrop-filter: blur(8px);
    pointer-events: none;
  }

  .slideshow-container .numbertext {
    top: 12px;
    right: 12px;
    padding: 6px 10px;
    border-radius: 999px;
    font-size: 12px;
  }

  .slideshow-container .text {
    left: 12px;
    bottom: 12px;
    padding: 8px 12px;
    border-radius: 8px;
    font-size: 14px;
    font-weight: 600;
  }

  .slideshow-container .prev,
  .slideshow-container .next {
    position: absolute;
    z-index: 3;
    top: 50%;
    transform: translateY(-50%);
    display: grid;
    place-items: center;
    width: 44px;
    height: 44px;
    padding: 0;
    border: 1px solid rgba(255, 255, 255, 0.18);
    border-radius: 50%;
    background: rgba(10, 10, 10, 0.72);
    color: #fff;
    cursor: pointer;
    text-decoration: none;
    user-select: none;
    transition: background 160ms ease, transform 160ms ease;
    backdrop-filter: blur(8px);
  }

  .slideshow-container .prev { left: 12px; }
  .slideshow-container .next { right: 12px; }

  .slideshow-container .prev:hover,
  .slideshow-container .next:hover {
    background: rgba(30, 30, 30, 0.92);
    transform: translateY(-50%) scale(1.06);
  }

  .slideshow-container .prev:focus-visible,
  .slideshow-container .next:focus-visible,
  body .dot:focus-visible {
    outline: 2px solid #fff;
    outline-offset: 3px;
  }

  body .dot {
    display: inline-block;
    width: 8px;
    height: 8px;
    margin: 0 4px;
    border: 0;
    border-radius: 999px;
    background: #777;
    cursor: pointer;
    transition: width 180ms ease, background 180ms ease;
  }

  body .dot.active {
    width: 24px;
    background: currentColor;
  }

  .slideshow-container .fade {
    animation: video-fade 280ms ease-out;
  }

  @keyframes video-fade {
    from { opacity: 0.45; }
    to { opacity: 1; }
  }

  @media (max-width: 640px) {
    .slideshow-container {
      margin: 1rem auto;
      border-radius: 12px;
    }

    .slideshow-container .prev,
    .slideshow-container .next {
      width: 38px;
      height: 38px;
    }

    .slideshow-container .prev { left: 8px; }
    .slideshow-container .next { right: 8px; }
  }

  @media (prefers-reduced-motion: reduce) {
    .slideshow-container .fade,
    .slideshow-container .prev,
    .slideshow-container .next,
    body .dot {
      animation: none;
      transition: none;
    }
  }
</style>

<div class="slideshow-container">
  <div class="mySlides fade">
    <div class="numbertext">1 / 3</div>
    <iframe width="560" height="315" src="https://www.youtube.com/embed/qRI1wH0w3jY?si=yjkUe_X-p53EdKsz" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
    <div class="text">Wohno</div>
  </div>

  <div class="mySlides fade">
    <div class="numbertext">2 / 3</div>
    <iframe width="560" height="315" src="https://www.youtube.com/embed/AQskRdO_4aM?si=WuBfTuNSixZbgHRh" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
    <div class="text">Music Video</div>
  </div>

  <div class="mySlides fade">
    <div class="numbertext">3 / 3</div>
    <iframe width="560" height="315" src="https://www.youtube.com/embed/e1N3CwW_4Ws?si=FgPmmmahAenY0sOp" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
    <div class="text">Wohno</div>
  </div>

  <a class="prev" onclick="plusSlides(-1)">&#10094;</a>
  <a class="next" onclick="plusSlides(1)">&#10095;</a>
</div>

<div style="text-align:center">
  <span class="dot" onclick="currentSlide(1)"></span>
  <span class="dot" onclick="currentSlide(2)"></span>
  <span class="dot" onclick="currentSlide(3)"></span>
</div>

<script>

let slideIndex = 1;
showSlides(slideIndex);

function plusSlides(n) {
  showSlides(slideIndex += n);
}

function currentSlide(n) {
  showSlides(slideIndex = n);
}

setInterval(() => plusSlides(1), 10000);

function showSlides(n) {
  const slides = document.getElementsByClassName("mySlides");
  const dots = document.getElementsByClassName("dot");

  if (n > slides.length) slideIndex = 1;
  if (n < 1) slideIndex = slides.length;

  for (let i = 0; i < slides.length; i++) {
    slides[i].style.display = "none";
  }

  for (let i = 0; i < dots.length; i++) {
    dots[i].className = dots[i].className.replace(" active", "");
  }

  if (slides.length > 0) {
    slides[slideIndex - 1].style.display = "block";
  }

  if (dots.length > 0) {
    dots[slideIndex - 1].className += " active";
  }
}
</script>