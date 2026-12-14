<template>
  <div class="lite-header">
    <DefaultNavbar @toggle-sidebar="$emit('toggle-sidebar')" />
    <!-- Leave Vue Router's /lite/ base and load the main site. -->
    <a class="version-link" href="/" aria-label="切换到新版" title="切换到新版">
      <svg width="16" height="16" viewBox="0 0 20 20" fill="none" stroke="currentColor"
           stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
        <path d="M3 6h14l-4-4M17 14H3l4 4" />
      </svg>
      新版
    </a>
  </div>
</template>

<script>
import DefaultNavbar from "@parent-theme/components/Navbar.vue";
export default { components: { DefaultNavbar } };
</script>

<style>
.lite-header .navbar .links {
  right: 7rem;
}
.lite-header .version-link {
  position: fixed;
  z-index: 21;
  top: calc(1.8rem - 22px);
  right: 1.25rem;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 6px;
  box-sizing: border-box;
  height: 44px;
  padding: 0 12px;
  border: 1px solid #a2ada4;
  color: #142722;
  background: white;
  font-size: 14px;
  font-weight: 600;
}
.lite-header .version-link:hover,
.lite-header .version-link:focus-visible {
  background: #bbff3a;
  border-color: #142722;
}
@media (max-width: 1400px) {
  .lite-header .navbar .site-name { display: none; }
  .lite-header .search-box input:focus { max-width: 8rem; }
  .lite-header .nav-links .nav-item { margin-left: 0.75rem; }
}
@media (max-width: 1040px) {
  .lite-header .version-link { right: 0.75rem; }
  .lite-header .navbar .links { right: 6rem; padding: 0; }
  .lite-header .search-box input { left: 0; }
  .lite-header .search-box input:focus { width: min(10rem, calc(100vw - 15rem)); }
  .lite-header .search-box .suggestions { right: -5rem; max-width: calc(100vw - 4rem); }
}
</style>
