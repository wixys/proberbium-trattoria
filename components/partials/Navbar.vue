<template>
  <!-- Navigation-->
  <nav
    :class="[
      'navbar',
      'navbar-expand-xl',
      'navbar-light',
      'fixed-top',
      { 'navbar-margin-top bg-white shadow': navbarMarginTop },
    ]"
    id="mainNav"
  >
    <div class="container-fluid px-lg-5">
      <NuxtLink to="/es" class="navbar-brand"
        ><PartialsLogo :src="logo" :alt="logo" :class="'img-fluid me-3'" :width="'180'"
      /></NuxtLink>
      <button
        class="navbar-toggler navbar-toggler-right"
        type="button"
        data-bs-toggle="collapse"
        data-bs-target="#navbarResponsive"
        aria-controls="navbarResponsive"
        aria-expanded="false"
        aria-label="Toggle navigation"
      >
        <i class="bi bi-list fs-5"></i>
      </button>
      <div class="collapse navbar-collapse" id="navbarResponsive">
        <ul class="navbar-nav ms-auto me-xl-3 justify-content-xl-center">
          <li class="nav-item" v-for="item in menuItems" :key="item.link">
            <template v-if="item.type === 'button'">
              <UiButtonsBaseButton
                :to="item.link"
                :buttonText="item.title"
                :icon="item.icon"
                :class="item.btn_class"
                @click="collapseNavbar"
              />
            </template>
            <template v-else>
              <NuxtLink
                :to="item.link"
                :class="[
                  'nav-link text-nowrap',
                  {
                    'is-active': isMenuItemActive(item.link),
                  },
                ]"
                @click="collapseNavbar"
                >{{ item.title }}</NuxtLink
              >
            </template>
          </li>
        </ul>
        <div class="d-flex justify-content-end">
          <a href="https://lauyama.com/booking" class="btn btn-outline-dark me-2 fw-bold text-nowrap" title="Reservar online" target="_blank"
            ><i class="bi bi-calendar-check me-2"></i> Reserva online</a
          >
        </div>
        <div class="d-flex justify-content-end">
          <a href="tel:916320574" class="btn btn-outline-dark fw-bold text-nowrap"
            ><i class="bi bi-telephone me-2"></i> 916 32 05 74</a
          >
        </div>
      </div>
    </div>
  </nav>
</template>

<script setup>
  const props = defineProps({
    isNavbarShrink: {
      type: Boolean,
      default: false,
    },
    navbarMarginTop: {
      type: Boolean,
      default: false,
    },
  });
  const { menuData } = useMenuData();
  const { companyData } = useCompanyData();
  const route = useRoute();
  const lang = route.params.lang || 'es'; // Default to 'en' if no lang param
  const { data: menuItemsData } = await menuData(lang);
  const { data: company } = await companyData(lang);

  const menuItems = computed(() =>
    (menuItemsData.value || []).filter((item) => item.position === 'navbar')
  );

  const logo = computed(() => {
    return company.value.attributes.logo;
  });

  const isMenuItemActive = (link) => {
    if (!link) return false;

    if (link.includes('#')) {
      const [path, hash] = link.split('#');
      if (!hash) return false;
      return route.path === path && route.hash === `#${hash}`;
    }

    return route.path === link && !route.hash;
  };

  // Shrink the navbar when page is scrolled
  const navbarShrink = () => {
    const navbarCollapsible = document.querySelector('#mainNav');
    if (!navbarCollapsible) return;

    if (window.scrollY === 0) {
      navbarCollapsible.classList.remove('navbar-shrink');
      navbarCollapsible.classList.remove('shadow');
    } else {
      navbarCollapsible.classList.add('navbar-shrink');
      navbarCollapsible.classList.add('shadow');
    }
  };

  //  Remove margin-top from navbar when page is scrolled
  const removeNavbarMarginTop = () => {
    const navbarCollapsible = document.querySelector('#mainNav');
    if (!navbarCollapsible) return;

    if (window.scrollY === 0) {
      navbarCollapsible.classList.add('navbar-margin-top');
    } else {
      navbarCollapsible.classList.remove('navbar-margin-top');
    }
  };
  // Collapse the navbar when a link is clicked
  const collapseNavbar = () => {
    const navbarToggler = document.querySelector('.navbar-toggler');
    const navbarCollapse = document.querySelector('#navbarResponsive');
    if (!navbarToggler || window.getComputedStyle(navbarToggler).display === 'none') return;

    if (navbarCollapse?.classList.contains('collapsing')) {
      navbarCollapse.addEventListener('shown.bs.collapse', () => navbarToggler.click(), {
        once: true,
      });
    } else if (navbarCollapse?.classList.contains('show')) {
      navbarToggler.click();
    }
  };

  onMounted(() => {
    // Shrink the navbar when page is scrolled
    if (props.isNavbarShrink) window.addEventListener('scroll', navbarShrink);
    else if (props.navbarMarginTop) window.addEventListener('scroll', removeNavbarMarginTop);
    // setAsNavbarShrink();

    // Activate Bootstrap scrollspy on the main nav element
    const mainNav = document.querySelector('#mainNav');

    if (mainNav) {
      if (document.querySelector(mainNav.getAttribute('data-bs-target'))) {
        new bootstrap.ScrollSpy(document.body, {
          target: '#mainNav',
          rootMargin: '0px 0px -40%',
        });
      }
    }
  });

  onBeforeUnmount(() => {
    // Shrink the navbar when page is scrolled
    if (props.isNavbarShrink) window.addEventListener('scroll', navbarShrink);
  });
</script>

<style>
  .nav-link.is-active {
    color: rgb(161, 100, 104);
    outline: none;
    border-bottom: 0.25rem solid rgb(161, 100, 104);
    z-index: 10000;
  }

  .navbar {
    margin-top: 0; /* Valor inicial del margin-top */
    transition: margin-top 0.5s ease-in-out; /* Transición suave */
  }

  .navbar-margin-top {
    margin-top: 59px;
  }

  @media (min-width: 992px) and (max-width: 1199.98px) {
    #mainNav .nav-link {
      padding: 0.75rem 0;
    }
  }
</style>
