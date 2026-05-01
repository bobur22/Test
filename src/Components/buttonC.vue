<template>
    <div class="text-end py-3">
        <button type="button" class="btn btn-primary fs-6" data-bs-toggle="modal" data-bs-target="#exampleModal">Add data</button>
    </div>

    <!-- Modal -->
    <div class="modal fade" id="exampleModal" tabindex="-1" aria-labelledby="exampleModalLabel" aria-hidden="true">
    <div class="modal-dialog modal-dialog-centered modal-lg" @keyup.enter="addNewItem">
        <div class="modal-content">
        <div class="modal-header">
            <h5 class="modal-title" id="exampleModalLabel">Enter data:</h5>
            <button type="button" class="btn-close" data-bs-dismiss="modal" aria-label="Close"></button>
        </div>
        <div class="modal-body">
            <div class="row">
                <div class="col">
                    <p>First Name:</p>
                    <input class="form-control" type="text" v-model.lazy="first_name" placeholder="Boburjon">
                </div>
                <div class="col">
                    <p>Last Name:</p>
                    <input class="form-control" type="text" v-model.lazy="last_name" placeholder="Allayorov">
            </div>
            </div>

            <div class="row pt-4">
                <div class="col">
                    <p>Age</p>
                    <input class="form-control" type="text" v-model.lazy="age" placeholder="20">
                </div>
                <div class="col">
                    <p>Phone</p>
                    <input class="form-control" type="text" v-model.lazy="phone_number" placeholder="+998949933151">
                </div>
            </div>
        
        </div>
        <div class="modal-footer">
            <button type="button" class="btn btn-secondary" data-bs-dismiss="modal">Close</button>
            <button type="button" class="btn btn-primary" @click="addNewItem">Save changes</button>
        </div>
        </div>
    </div>
    </div>
</template>

<script>
    export default {
        data() {
            return {
                first_name: "",
                last_name: "",
                age: null,
                phone_number: null,
                count:1,
            }
        },
        
        methods: {
            addNewItem() {
                this.$emit('add-item', {id: this.count++, first_name: this.first_name, last_name: this.last_name, age: this.age, phone_number: this.phone_number })
                this.first_name = ''
                this.last_name = ''
                this.age = ''
                this.phone_number = ''
            }
        }
    }
</script>