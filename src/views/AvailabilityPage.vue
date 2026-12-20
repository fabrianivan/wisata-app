<template>
  <div>
    <SearchBar @search="handleSearch" />
    <Tabs />
  </div>
</template>

<script>
import SearchBar from "../components/SearchBar.vue";
import Tabs from "../components/Tabs.vue";

export default {
  components: { SearchBar, Tabs },
  methods: {
    handleSearch(query) {
      console.log("Search query:", query);
      // Implement API search call here
    },
  },
};
</script>
