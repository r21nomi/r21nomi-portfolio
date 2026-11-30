<template>
    <div class="root"></div>
</template>

<script lang="ts">
import { Component, Vue } from "nuxt-property-decorator";

@Component({
    components: {}
})
export default class LandscapePainterPage extends Vue {
    mounted() {
        window.location.href =
            "https://landscape-painter.vercel.app/?painter=oil&thickness=0.07&speed=1.4&count=50&brush=1&source=camera&rotation=0&overlay=0&opacity=0.5";
    }
}
</script>

<style scoped lang="stylus">
@require '~@/assets/style/variables'
@require '~@/assets/style/mixin'
</style>
