<template>
  <the-header title = "Remember me"></the-header>
  <the-resources></the-resources>
    
</template>


<script>
// import TheId from './components/TheId.vue';
// import TheTitle from './components/TheTitle.vue';
// import TheDescription from './components/TheDesciption.vue';
// import TheLink from './components/TheLink.vue';
// import LearningResource from './components/learning-resources/LearningResource.vue';



import TheHeader from './components/learning-resources/Layouts/TheHeader.vue';

import TheResources from './components/learning-resources/TheResources.vue';

export default {

    components: {
      // TheId,
      // TheTitle,
      // TheDescription,
      // TheLink,
      TheHeader,
      TheResources
      // LearningResource
    }
};
  
</script>

<style>

@import url('https://fonts.googleapis.com/css2?family=Roboto:wght@100;300;400;500;700;900&display=swap');

*{
  box-sizing: border-box;
}
html{
  font-family: 'Roboto',sans-serif;
}

body{
  margin:0;
}
</style>