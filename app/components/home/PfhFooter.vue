<script setup lang="ts">
// Новый общий подвал дизайнера (T131 «Подвал», page27583923), один на все страницы вместо старого подвала Zero Block.
import '~/assets/css/pfh.css'
import footerHtml from './html/footer.html?raw'
import footerOpenHtml from './html/footer-open.html?raw'
import giftOfferHtml from './html/gift-offer.html?raw'
import { SALES_OPEN } from '~/data/sales'
import { decorateLinks, bindSpaLinks } from '~/utils/pfh'

const route = useRoute()
const router = useRouter()
const root = ref<HTMLElement | null>(null)
const html = computed(() => {
  const path = route.path.replace(/\/+$/, '') || '/'
  const open = path === '/open' || path === '/pred' || (path === '/' && SALES_OPEN)
  return (open ? footerOpenHtml : footerHtml).replace('<!-- gift-certificate-offer -->', () => giftOfferHtml)
})
let off: (() => void) | null = null
function setup() {
  off?.()
  if (!root.value) return
  off = bindSpaLinks(root.value, (to) => router.push(to))
  decorateLinks(root.value)
}
onMounted(setup)
watch(html, () => nextTick(setup), { flush: 'post' })
onBeforeUnmount(() => off?.())
</script>

<template>
  <div ref="root" class="pfh pfh-foot" v-html="html" />
</template>

<style>
.pfh .foot .gift-offer {
  min-width: 0;
}
.pfh .foot .gift-offer summary {
  cursor: pointer;
  display: list-item;
  width: fit-content;
}
.pfh .foot .gift-offer summary:hover,
.pfh .foot .gift-offer summary:focus-visible {
  color: #fff;
}
.pfh .foot .gift-offer__text {
  margin: 1rem 0;
  max-width: 72ch;
  padding: clamp(16px, 2vw, 28px);
  border-radius: 12px;
  background: #fff;
  color: #262626;
  font-size: 16px;
  line-height: 1.6;
  overflow-wrap: anywhere;
}
.pfh .foot .gift-offer__text h2,
.pfh .foot .gift-offer__text h3 {
  color: inherit;
  font-weight: 700;
  line-height: 1.25;
  scroll-margin-top: 80px;
}
.pfh .foot .gift-offer__text h2 {
  margin: 0 0 .75rem;
  font-size: 1.5rem;
}
.pfh .foot .gift-offer__text h3 {
  margin: 1.5rem 0 .75rem;
  font-size: 1.2rem;
}
.pfh .foot .gift-offer__text ol,
.pfh .foot .gift-offer__text ul {
  margin: 0 0 .8rem;
  padding-inline-start: 1.5rem;
}
.pfh .foot .gift-offer__text ol { list-style: decimal; }
.pfh .foot .gift-offer__text ul { list-style: disc; }
.pfh .foot .gift-offer__text a,
.pfh .foot .gift-offer__text a:hover {
  color: inherit;
  text-decoration: underline;
}
@media (min-width: 1024px) {
  .pfh .foot__cols:has(.gift-offer[open]) {
    grid-template-columns: minmax(0, 1fr) minmax(0, 3fr) minmax(0, 1fr);
  }
}
</style>
