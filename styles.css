:root {
    --navy: #061a38;
    --navy-dark: #031329;
    --navy-light: #0b2a55;
    --blue: #123d7b;
    --blue-soft: #eaf3ff;
    --yellow: #ffbd00;
    --yellow-light: #ffc82e;
    --white: #ffffff;
    --gray-50: #f8fafc;
    --gray-100: #f1f5f9;
    --gray-200: #e5eaf1;
    --gray-500: #667085;
    --gray-700: #344054;
    --red: #e72d32;
    --shadow: 0 8px 25px rgba(9, 35, 70, 0.09);
    --radius: 12px;
    --transition: all 0.3s ease;
}

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

html {
    scroll-behavior: smooth;
    scroll-padding-top: 85px;
}

body {
    font-family: Arial, Helvetica, sans-serif;
    color: var(--navy);
    background: var(--white);
    line-height: 1.5;
}

button,
a,
input,
textarea,
select {
    font: inherit;
}

button,
a {
    -webkit-tap-highlight-color: transparent;
}

a {
    text-decoration: none;
    color: inherit;
}

button {
    border: 0;
    cursor: pointer;
}

.container {
    width: min(1060px, calc(100% - 48px));
    margin: 0 auto;
}

/* HEADER */

.site-header {
    height: 95px;
    background: var(--navy-dark);
    color: white;
    position: sticky;
    top: 0;
    z-index: 1000;
    border-bottom: 1px solid rgba(255,255,255,0.04);
}

.header-container {
    height: 100%;
    display: flex;
    align-items: center;
    justify-content: space-between;
}

.logo {
    display: flex;
    align-items: center;
    gap: 7px;
    min-width: 205px;
}

.logo-shield {
    width: 38px;
    height: 49px;
    color: var(--yellow);
}

.logo-shield svg {
    width: 100%;
    height: 100%;
}

.logo-text {
    display: flex;
    flex-direction: column;
    line-height: 0.95;
}

.logo-text strong {
    font-size: 20px;
    letter-spacing: -0.7px;
}

.logo-text strong:nth-child(2) {
    color: var(--yellow);
}

.logo-text span {
    margin-top: 6px;
    font-size: 8px;
    letter-spacing: 0.7px;
    color: #aebbd0;
}

.main-nav {
    display: flex;
    align-items: center;
    gap: 27px;
}

.nav-link {
    position: relative;
    color: #edf2f9;
    font-size: 12px;
    font-weight: 700;
    white-space: nowrap;
    padding: 36px 0;
    transition: var(--transition);
}

.nav-link:hover,
.nav-link.active {
    color: white;
}

.nav-link.active::after {
    content: "";
    position: absolute;
    height: 4px;
    left: 0;
    right: 0;
    bottom: 28px;
    background: var(--yellow);
    border-radius: 3px;
}

.header-button,
.primary-button {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    gap: 8px;
    background: var(--yellow);
    color: #111;
    font-weight: 800;
    border-radius: 8px;
    transition: var(--transition);
}

.header-button {
    min-height: 39px;
    padding: 0 17px;
    font-size: 12px;
}

.header-button svg,
.primary-button svg {
    width: 19px;
    height: 19px;
}

.header-button:hover,
.primary-button:hover {
    background: var(--yellow-light);
    transform: translateY(-2px);
    box-shadow: 0 7px 18px rgba(255, 189, 0, 0.25);
}

.menu-toggle {
    display: none;
    width: 43px;
    height: 43px;
    background: transparent;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    gap: 5px;
}

.menu-toggle span {
    display: block;
    width: 25px;
    height: 2px;
    border-radius: 3px;
    background: white;
    transition: var(--transition);
}

/* HERO */

.hero {
    min-height: 327px;
    position: relative;
    overflow: hidden;
    color: white;
    background:
        radial-gradient(circle at 78% 50%, rgba(24, 73, 132, 0.55), transparent 31%),
        linear-gradient(110deg, #061a38 0%, #061d3d 55%, #06172f 100%);
}

.hero-network {
    position: absolute;
    inset: 0;
    opacity: 0.3;
    background-image:
        linear-gradient(135deg, transparent 49.6%, rgba(53, 111, 178, 0.32) 50%, transparent 50.4%),
        linear-gradient(45deg, transparent 49.6%, rgba(53, 111, 178, 0.2) 50%, transparent 50.4%);
    background-size: 220px 130px;
    pointer-events: none;
}

.hero-network::after {
    content: "";
    position: absolute;
    inset: 0;
    background-image:
        radial-gradient(circle, #2870bb 2px, transparent 3px);
    background-size: 90px 60px;
}

.hero-content {
    min-height: 327px;
    position: relative;
    display: flex;
    align-items: center;
    justify-content: space-between;
}

.hero-copy {
    width: 51%;
    position: relative;
    z-index: 3;
}

.hero-kicker {
    display: none;
    color: var(--yellow);
    font-size: 12px;
    font-weight: 800;
    letter-spacing: 1.5px;
    margin-bottom: 8px;
}

.hero h1 {
    font-size: clamp(37px, 4vw, 52px);
    line-height: 1.08;
    letter-spacing: -1.8px;
    margin-bottom: 13px;
}

.hero h1 span {
    color: var(--yellow);
}

.hero-description {
    max-width: 470px;
    font-size: 16px;
    line-height: 1.48;
    color: #f1f5fb;
    margin-bottom: 17px;
}

.primary-button {
    min-height: 40px;
    padding: 0 17px;
    font-size: 13px;
}

.hero-visual {
    width: 49%;
    height: 327px;
    position: relative;
}

/* Hacker illustration */

.hacker {
    position: absolute;
    width: 350px;
    height: 315px;
    right: 44px;
    bottom: -5px;
    z-index: 2;
}

.hood {
    position: absolute;
    width: 178px;
    height: 178px;
    left: 87px;
    top: 16px;
    background: linear-gradient(140deg, #546681, #1a293e 55%, #0a1424);
    border-radius: 50% 50% 43% 43%;
    clip-path: polygon(50% 0, 87% 27%, 100% 70%, 78% 100%, 22% 100%, 0 70%, 13% 27%);
    box-shadow: inset 20px 5px 25px rgba(255,255,255,0.08);
}

.face {
    position: absolute;
    width: 119px;
    height: 102px;
    left: 30px;
    top: 59px;
    border-radius: 47% 47% 50% 50%;
    background: radial-gradient(ellipse at 50% 35%, #07101e 0%, #030a13 70%);
    transform: perspective(120px) rotateX(-2deg);
}

.body {
    position: absolute;
    left: 40px;
    bottom: 0;
    width: 270px;
    height: 205px;
    border-radius: 48% 48% 0 0;
    background: linear-gradient(105deg, #192a42, #071526 50%, #1a2c44);
    clip-path: polygon(25% 0, 75% 0, 100% 100%, 0 100%);
}

.laptop {
    position: absolute;
    z-index: 5;
    width: 225px;
    height: 145px;
    left: 63px;
    bottom: -3px;
}

.laptop-screen {
    position: absolute;
    left: 0;
    top: 0;
    width: 225px;
    height: 127px;
    border: 4px solid #6d7c96;
    border-radius: 8px 8px 4px 4px;
    background:
        radial-gradient(circle at center, rgba(18,34,57,0.8), rgba(4,12,22,0.98));
    box-shadow: 0 0 0 1px #1c2b40, 0 10px 25px rgba(0,0,0,0.3);
}

.laptop-base {
    position: absolute;
    width: 250px;
    height: 13px;
    left: -12px;
    bottom: 0;
    background: linear-gradient(#73829a, #28394f);
    clip-path: polygon(5% 0, 95% 0, 100% 100%, 0 100%);
    border-radius: 3px;
}

.skull {
    position: absolute;
    width: 61px;
    height: 65px;
    left: 80px;
    top: 30px;
    background: #62718b;
    border-radius: 50% 50% 45% 45%;
    opacity: 0.82;
}

.skull::after {
    content: "";
    position: absolute;
    left: 19px;
    bottom: -8px;
    width: 25px;
    height: 17px;
    background: #62718b;
    clip-path: polygon(15% 0, 85% 0, 100% 100%, 0 100%);
}

.skull-eyes {
    display: flex;
    gap: 11px;
    position: absolute;
    top: 20px;
    left: 12px;
}

.skull-eyes span {
    width: 16px;
    height: 14px;
    background: #15243a;
    border-radius: 50%;
    transform: rotate(-20deg);
}

.skull-eyes span:last-child {
    transform: rotate(20deg);
}

.skull-nose {
    position: absolute;
    width: 8px;
    height: 8px;
    left: 26px;
    top: 37px;
    background: #15243a;
    clip-path: polygon(50% 0, 100% 100%, 0 100%);
}

.skull-mouth {
    position: absolute;
    width: 28px;
    height: 9px;
    left: 17px;
    top: 48px;
    background: #17263b;
    display: flex;
    justify-content: space-around;
}

.skull-mouth i {
    width: 2px;
    height: 9px;
    background: #6d7c96;
}

/* Floating hero elements */

.warning-symbol {
    position: absolute;
    left: 20px;
    top: 60px;
    width: 64px;
    height: 57px;
    background: #e52e32;
    color: white;
    clip-path: polygon(50% 0, 100% 100%, 0 100%);
    display: flex;
    justify-content: center;
    align-items: center;
    padding-top: 15px;
    font-size: 39px;
    font-weight: 900;
    z-index: 8;
}

.floating-card {
    position: absolute;
    background: #eaf0f9;
    border: 1px solid rgba(255,255,255,0.35);
    box-shadow: 0 10px 25px rgba(0,0,0,0.18);
    z-index: 8;
}

.login-card {
    right: 4px;
    top: 62px;
    width: 108px;
    height: 87px;
    border-radius: 6px;
    padding: 9px;
    display: grid;
    grid-template-columns: 26px 1fr;
    gap: 4px;
}

.mini-user {
    width: 22px;
    height: 22px;
    border-radius: 50%;
    background: #687e9c;
    position: relative;
}

.mini-user::after {
    content: "";
    position: absolute;
    width: 25px;
    height: 10px;
    left: -1px;
    top: 20px;
    background: #687e9c;
    border-radius: 8px 8px 2px 2px;
}

.login-card > div:nth-child(2) span {
    display: block;
    width: 48px;
    height: 4px;
    background: #71839e;
    margin: 3px 0;
}

.login-card .short {
    width: 32px !important;
}

.mini-input {
    grid-column: 1 / 3;
    height: 14px;
    border-radius: 2px;
    background: #b2bfd0;
    color: #596a82;
    font-size: 9px;
    padding-left: 6px;
    line-height: 14px;
}

.credit-card {
    left: 4px;
    bottom: 100px;
    width: 77px;
    height: 53px;
    border-radius: 5px;
    padding: 8px;
}

.card-line {
    width: 42px;
    height: 5px;
    background: #586d8a;
    border-radius: 2px;
    margin-bottom: 7px;
}

.card-chip {
    width: 13px;
    height: 9px;
    border: 1px solid #60738d;
    border-radius: 2px;
    margin-bottom: 5px;
}

.card-number {
    width: 46px;
    height: 3px;
    background: #8292a9;
    margin-bottom: 3px;
}

.card-number.short {
    width: 30px;
}

.floating-mail {
    position: absolute;
    right: 2px;
    bottom: 95px;
    width: 63px;
    z-index: 9;
}

.floating-mail svg {
    display: block;
    width: 63px;
}

.floating-mail b {
    position: absolute;
    right: -7px;
    top: -9px;
    width: 25px;
    height: 25px;
    border-radius: 50%;
    background: #df2f32;
    display: grid;
    place-items: center;
    font-size: 13px;
}

.floating-lock {
    position: absolute;
    right: 1px;
    bottom: 17px;
    width: 61px;
    height: 61px;
    background: var(--red);
    border-radius: 50%;
    display: grid;
    place-items: center;
    z-index: 9;
}

.floating-lock svg {
    width: 35px;
}

.circuit {
    position: absolute;
    height: 1px;
    background: #2b6da9;
    opacity: 0.45;
}

.circuit::before,
.circuit::after {
    content: "";
    position: absolute;
    width: 7px;
    height: 7px;
    border-radius: 50%;
    background: #2776ba;
    top: -3px;
}

.circuit::before {
    left: 0;
}

.circuit::after {
    right: 0;
}

.circuit-one {
    width: 125px;
    top: 70px;
    left: -70px;
}

.circuit-two {
    width: 160px;
    top: 115px;
    left: -35px;
}

.circuit-three {
    width: 100px;
    top: 195px;
    right: -25px;
}

/* SECTION HEADING */

.section-heading {
    text-align: center;
    margin-bottom: 20px;
}

.section-heading h2 {
    font-size: 21px;
    line-height: 1.2;
    letter-spacing: -0.5px;
}

.section-heading span {
    display: block;
    width: 52px;
    height: 3px;
    margin: 9px auto 0;
    background: var(--yellow);
}

/* SCAMS */

.scam-section {
    background: #fff;
    padding: 12px 0 17px;
}

.scam-grid {
    display: grid;
    grid-template-columns: repeat(6, 1fr);
    gap: 12px;
}

.scam-card {
    min-height: 180px;
    text-align: center;
    padding: 11px 13px 13px;
    border-radius: 10px;
    background: white;
    box-shadow: var(--shadow);
    border: 1px solid #edf0f5;
    transition: var(--transition);
}

.scam-card:hover {
    transform: translateY(-5px);
    box-shadow: 0 13px 30px rgba(7, 32, 65, 0.14);
}

.scam-icon {
    width: 61px;
    height: 61px;
    margin: 0 auto 9px;
    border-radius: 50%;
    background: #ffbf22;
    color: var(--navy);
    display: grid;
    place-items: center;
}

.scam-icon svg {
    width: 34px;
    height: 34px;
}

.scam-card h3 {
    font-size: 13px;
    line-height: 1.2;
    margin-bottom: 4px;
}

.scam-card p {
    color: #526177;
    font-size: 11.5px;
    line-height: 1.45;
}

/* PROTECTION */

.protection-section {
    background: linear-gradient(#edf5fe, #e7f1fb);
    padding: 10px 0 20px;
}

.protection-grid {
    display: grid;
    grid-template-columns: repeat(5, 1fr);
}

.protection-item {
    display: flex;
    gap: 10px;
    padding: 4px 16px;
    min-height: 72px;
    border-right: 1px solid #cddceb;
}

.protection-item:first-child {
    padding-left: 5px;
}

.protection-item:last-child {
    border-right: 0;
}

.protection-icon {
    flex: 0 0 43px;
    width: 43px;
    height: 48px;
    color: #071f67;
}

.protection-icon svg {
    width: 100%;
    height: 100%;
}

.protection-item h3 {
    font-size: 11.5px;
    margin: 2px 0 3px;
}

.protection-item p {
    font-size: 10px;
    line-height: 1.42;
    color: #33445d;
}

/* BANNER */

.protect-banner {
    padding: 0 0 8px;
    background: #e7f1fb;
}

.banner-container {
    min-height: 100px;
    border-radius: 11px;
    background: linear-gradient(100deg, #071e43, #061b3c);
    color: white;
    display: grid;
    grid-template-columns: 105px 1fr 310px;
    align-items: center;
    gap: 14px;
    padding: 12px 28px;
}

.banner-shield {
    width: 68px;
    color: var(--yellow);
}

.banner-shield svg {
    width: 100%;
}

.banner-copy h2 {
    font-size: 17px;
    margin-bottom: 1px;
}

.banner-copy p {
    font-size: 12px;
    color: #e7edf6;
}

.banner-copy strong {
    color: var(--yellow);
    font-size: 12px;
}

.report-button {
    height: 70px;
    display: grid;
    grid-template-columns: 55px 1fr 20px;
    align-items: center;
    gap: 8px;
    padding: 7px 12px;
    border: 1px solid #8997af;
    border-radius: 8px;
    background: transparent;
    color: white;
    text-align: left;
    transition: var(--transition);
}

.report-button:hover {
    background: rgba(255,255,255,0.08);
    border-color: var(--yellow);
}

.report-icon {
    display: grid;
    place-items: center;
    height: 100%;
}

.report-icon svg {
    width: 38px;
}

.report-button strong {
    display: block;
    font-size: 12px;
    margin-bottom: 2px;
}

.report-button span:not(.arrow) {
    display: block;
    font-size: 10px;
    line-height: 1.3;
    color: #d7dfeb;
}

.arrow {
    font-size: 31px;
    line-height: 1;
}

/* ABOUT / CONTACT */

.about-section,
.contact-section {
    padding: 55px 0;
}

.about-section {
    background: white;
}

.about-container,
.contact-container {
    display: grid;
    grid-template-columns: 0.8fr 1.2fr;
    gap: 70px;
    align-items: center;
}

.small-label {
    display: inline-block;
    color: #154d95;
    font-size: 11px;
    font-weight: 800;
    letter-spacing: 1.5px;
    margin-bottom: 7px;
}

.about-container h2,
.contact-container h2 {
    font-size: 30px;
    line-height: 1.15;
}

.about-container p,
.contact-container p {
    color: #56657b;
    font-size: 15px;
    line-height: 1.7;
}

.contact-section {
    background: var(--blue-soft);
}

.contact-container {
    grid-template-columns: 1fr auto;
}

.contact-container .primary-button {
    white-space: nowrap;
}

/* FOOTER */

.site-footer {
    min-height: 57px;
    background: var(--navy-dark);
    color: #e7edf6;
}

.footer-container {
    min-height: 57px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    font-size: 10px;
}

.social-links {
    display: flex;
    align-items: center;
    gap: 18px;
}

.social-links a {
    font-weight: 900;
    font-size: 15px;
    transition: var(--transition);
}

.social-links a:hover {
    color: var(--yellow);
    transform: translateY(-2px);
}

/* MODAL */

.modal-overlay {
    position: fixed;
    inset: 0;
    z-index: 2000;
    background: rgba(2, 14, 31, 0.72);
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 20px;
    opacity: 0;
    visibility: hidden;
    transition: var(--transition);
}

.modal-overlay.show {
    opacity: 1;
    visibility: visible;
}

.modal {
    width: min(490px, 100%);
    max-height: 90vh;
    overflow-y: auto;
    position: relative;
    background: white;
    border-radius: 14px;
    padding: 32px;
    box-shadow: 0 25px 80px rgba(0,0,0,0.3);
    transform: translateY(20px);
    transition: var(--transition);
}

.modal-overlay.show .modal {
    transform: translateY(0);
}

.modal-close {
    position: absolute;
    top: 13px;
    right: 16px;
    width: 35px;
    height: 35px;
    border-radius: 50%;
    background: var(--gray-100);
    font-size: 25px;
    color: var(--gray-700);
}

.modal-icon {
    width: 46px;
    height: 46px;
    border-radius: 50%;
    background: #ffe1e1;
    color: var(--red);
    display: grid;
    place-items: center;
    font-size: 27px;
    font-weight: 900;
    margin-bottom: 12px;
}

.modal h2 {
    font-size: 25px;
    color: var(--navy);
    margin-bottom: 7px;
}

.modal > p {
    color: var(--gray-500);
    font-size: 13px;
    margin-bottom: 20px;
}

.modal form {
    display: flex;
    flex-direction: column;
}

.modal label {
    color: var(--navy);
    font-size: 12px;
    font-weight: 700;
    margin: 10px 0 5px;
}

.modal select,
.modal textarea {
    width: 100%;
    border: 1px solid #ccd5e1;
    border-radius: 7px;
    padding: 10px 12px;
    color: #344054;
    background: white;
    outline: none;
    transition: var(--transition);
}

.modal textarea {
    resize: vertical;
}

.modal select:focus,
.modal textarea:focus {
    border-color: var(--blue);
    box-shadow: 0 0 0 3px rgba(18,61,123,0.1);
}

.modal .primary-button {
    margin-top: 18px;
}

.form-message {
    text-align: center;
    font-size: 12px;
    margin-top: 10px;
    min-height: 18px;
}

.form-message.success {
    color: #16803c;
}

.form-message.error {
    color: var(--red);
}

/* TABLET */

@media (max-width: 1050px) {
    .main-nav {
        gap: 17px;
    }

    .nav-link {
        font-size: 11px;
    }

    .header-button {
        padding: 0 12px;
    }

    .hero-copy {
        width: 54%;
    }

    .hero-visual {
        width: 46%;
    }

    .hacker {
        transform: scale(0.9);
        transform-origin: bottom right;
        right: -5px;
    }

    .login-card {
        right: -5px;
    }

    .scam-card {
        padding-left: 8px;
        padding-right: 8px;
    }

    .protection-item {
        padding-left: 9px;
        padding-right: 9px;
    }
}

/* MOBILE */

@media (max-width: 800px) {
    .site-header {
        height: 72px;
    }

    .header-container {
        position: relative;
    }

    .logo {
        min-width: auto;
    }

    .logo-text strong {
        font-size: 17px;
    }

    .logo-text span {
        font-size: 7px;
    }

    .logo-shield {
        width: 32px;
        height: 43px;
    }

    .menu-toggle {
        display: flex;
        z-index: 1002;
    }

    .main-nav {
        position: absolute;
        top: 72px;
        left: 0;
        width: 100%;
        background: var(--navy-dark);
        padding: 15px 24px 22px;
        flex-direction: column;
        align-items: stretch;
        gap: 0;
        opacity: 0;
        visibility: hidden;
        transform: translateY(-8px);
        transition: var(--transition);
        box-shadow: 0 12px 20px rgba(0,0,0,0.25);
    }

    .main-nav.open {
        opacity: 1;
        visibility: visible;
        transform: translateY(0);
    }

    .nav-link {
        padding: 13px 0;
        border-bottom: 1px solid rgba(255,255,255,0.08);
    }

    .nav-link.active::after {
        display: none;
    }

    .header-button {
        margin-top: 14px;
        min-height: 44px;
    }

    .hero {
        min-height: auto;
    }

    .hero-content {
        min-height: auto;
        padding: 48px 0 35px;
        flex-direction: column;
    }

    .hero-copy {
        width: 100%;
        text-align: center;
    }

    .hero-kicker {
        display: block;
    }

    .hero h1 {
        font-size: clamp(35px, 10vw, 52px);
        letter-spacing: -1.5px;
    }

    .hero-description {
        margin: 0 auto 20px;
        max-width: 590px;
        font-size: 14px;
    }

    .hero-visual {
        width: 100%;
        height: 290px;
        margin-top: 25px;
    }

    .hacker {
        transform: scale(0.78);
        transform-origin: bottom center;
        right: 50%;
        transform: translateX(50%) scale(0.78);
    }

    .login-card {
        right: 5%;
        top: 27px;
    }

    .credit-card {
        left: 5%;
        bottom: 80px;
    }

    .warning-symbol {
        left: 8%;
        top: 45px;
        transform: scale(0.8);
    }

    .floating-mail {
        right: 4%;
        bottom: 80px;
    }

    .floating-lock {
        right: 6%;
        bottom: 10px;
    }

    .scam-section {
        padding: 35px 0;
    }

    .section-heading {
        margin-bottom: 22px;
    }

    .scam-grid {
        grid-template-columns: repeat(2, 1fr);
        gap: 13px;
    }

    .scam-card {
        min-height: 190px;
        padding: 16px 14px;
    }

    .protection-section {
        padding: 35px 0 25px;
    }

    .protection-grid {
        grid-template-columns: repeat(2, 1fr);
        gap: 0;
    }

    .protection-item,
    .protection-item:first-child {
        border-right: 0;
        border-bottom: 1px solid #cddceb;
        padding: 14px 8px;
    }

    .protection-item:nth-last-child(-n+2) {
        border-bottom: 0;
    }

    .banner-container {
        grid-template-columns: 65px 1fr;
        padding: 20px;
        gap: 10px;
    }

    .banner-shield {
        width: 52px;
    }

    .banner-copy h2 {
        font-size: 15px;
    }

    .report-button {
        grid-column: 1 / -1;
        width: 100%;
    }

    .about-section,
    .contact-section {
        padding: 42px 0;
    }

    .about-container,
    .contact-container {
        grid-template-columns: 1fr;
        gap: 20px;
    }

    .contact-container .primary-button {
        width: fit-content;
    }

    .footer-container {
        padding: 15px 0;
        flex-wrap: wrap;
        gap: 12px;
        justify-content: center;
        text-align: center;
    }
}

/* SMALL MOBILE */

@media (max-width: 480px) {
    .container {
        width: min(100% - 30px, 1060px);
    }

    .logo-text strong {
        font-size: 15px;
    }

    .hero-content {
        padding-top: 38px;
    }

    .hero h1 {
        font-size: 36px;
    }

    .hero-description {
        font-size: 13px;
    }

    .primary-button {
        font-size: 11px;
        padding: 0 14px;
    }

    .hero-visual {
        height: 260px;
    }

    .hacker {
        transform: translateX(50%) scale(0.68);
    }

    .warning-symbol {
        left: -2px;
    }

    .login-card {
        right: -8px;
        transform: scale(0.8);
    }

    .floating-mail {
        right: -5px;
        transform: scale(0.8);
    }

    .floating-lock {
        right: -2px;
        transform: scale(0.85);
    }

    .credit-card {
        left: -8px;
        transform: scale(0.8);
    }

    .scam-grid {
        grid-template-columns: 1fr;
    }

    .scam-card {
        min-height: auto;
        padding: 18px 20px;
    }

    .scam-card p {
        max-width: 270px;
        margin: 0 auto;
    }

    .protection-grid {
        grid-template-columns: 1fr;
    }

    .protection-item,
    .protection-item:first-child,
    .protection-item:nth-last-child(-n+2) {
        border-bottom: 1px solid #cddceb;
    }

    .protection-item:last-child {
        border-bottom: 0;
    }

    .banner-container {
        grid-template-columns: 1fr;
        text-align: center;
    }

    .banner-shield {
        margin: 0 auto;
    }

    .report-button {
        text-align: left;
    }

    .about-container h2,
    .contact-container h2 {
        font-size: 25px;
    }

    .contact-container .primary-button {
        width: 100%;
    }

    .footer-container {
        flex-direction: column;
    }
} 