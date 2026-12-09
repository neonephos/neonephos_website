---
layout: false
---

<script setup>
import { onMounted } from 'vue'
import { useRouter, withBase } from 'vitepress'

const router = useRouter()

onMounted(() => {
  router.go(withBase('/project_overview'))
})
</script>

<noscript>
  <meta http-equiv="refresh" content="0; url=/project_overview.html" />
</noscript>
