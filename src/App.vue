<template>
  <div class="base mx-auto w-75 shadow-lg p-3 mb-5 bg-body rounded" style="margin-top: 200px">
    <ButtonComponent @add-item="addItemToList" />
    <TableComponent :items="dataList" />
  </div>
</template>

<script>
  import ButtonComponent from './Components/buttonC.vue';
  import TableComponent from './Components/tableC.vue';

  export default {
    components: {
      ButtonComponent,
      TableComponent,
    },
    data() {
      return {
        dataList: []
      };
    },

    methods: {
      addItemToList(newItem) {
        this.dataList.push(newItem)
      }
    },
  };
</script>