<script>
    export default {
        props: {
            items: {
                type: Array,
                required: true,
            }
        }
    }
</script>

<template>
    <table class="table table-bordered">
        <thead>
            <tr>
                <th scope="col">ID</th>
                <th scope="col">First Name</th>
                <th scope="col">Last Name</th>
                <th scope="col">Age</th>
                <th scope="col">Phone Number</th>
            </tr>
        </thead>
        <tbody>
            <tr v-for="item in items" :key="item.id">
                <th scope="row">{{ item.id }}</th>
                <td>{{ item.first_name }}</td>
                <td>{{ item.last_name }}</td>
                <td>{{ item.age }}</td>
                <td>{{ item.phone_number }}</td>
            </tr>
        </tbody>
    </table>
</template>