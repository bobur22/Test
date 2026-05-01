<template>
    <div class="base mx-auto w-75 shadow-lg p-3 mb-5 bg-body rounded" style="margin-top: 200px">
        <div class="text-end py-3">
            <button type="button" class="btn btn-primary fs-6" data-bs-toggle="modal" data-bs-target="#exampleModal">Add data</button>
        </div>

        <!-- Modal -->
        <div class="modal fade" id="exampleModal" tabindex="-1" aria-labelledby="exampleModalLabel" aria-hidden="true">
        <div class="modal-dialog modal-dialog-centered modal-lg" @keyup.enter="addNewItem">
            <div class="modal-content">
            <div class="modal-header">
                <h5 class="modal-title" id="exampleModalLabel">Enter data:</h5>
                <button type="button" class="btn-close" data-bs-dismiss="modal" aria-label="Close"  @click="buttonClose"></button>
            </div>
            <div class="modal-body">
                <div class="row">
                    <div class="col">
                        <p>First Name:</p>
                        <input class="form-control" type="text" v-model.lazy="item.first_name" placeholder="Boburjon">
                    </div>
                    <div class="col">
                        <p>Last Name:</p>
                        <input class="form-control" type="text" v-model.lazy="item.last_name" placeholder="Allayorov">
                </div>
                </div>

                <div class="row pt-4">
                    <div class="col">
                        <p>Age</p>
                        <input class="form-control" type="text" v-model.lazy="item.age" placeholder="20">
                    </div>
                    <div class="col">
                        <p>Phone</p>
                        <input class="form-control" type="text" v-model.lazy="item.phone_number" placeholder="+998949933151">
                    </div>
                </div>
            
            </div>
            <div class="modal-footer">
                <button type="button" class="btn btn-secondary" data-bs-dismiss="modal" @click="buttonClose">Close</button>
                <button type="submit" class="btn btn-primary" data-bs-backdrop="static" @click="addItemToList">Add item</button>
            </div>
            </div>
        </div>
        </div>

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
                <tr v-for="item in dataList" :key="item.id">
                    <th scope="row">{{ item.id }}</th>
                    <td>{{ item.first_name }}</td>
                    <td>{{ item.last_name }}</td>
                    <td>{{ item.age }}</td>
                    <td>{{ item.phone_number }}</td>
                </tr>
            </tbody>
        </table>
    </div>
</template>

<script>
    export default {
        data() {
            return {
                dataList: [],
                item: {
                    id: 0,
                    first_name: null,
                    last_name: null,
                    age: null, 
                    phone_number: null,
                },
                count: 1,
            }
        },

        methods: {
            addItemToList(){
                // id is changing through count.
                this.item.id = this.count
                this.dataList.push(this.item)
                this.count++
                this.item = {};

                // This is for closing modal in the interface
                const modal = bootstrap.Modal.getInstance(document.getElementById('exampleModal'));
                modal.hide();
            },

            buttonClose() {
                this.item = {};
            }
        }
    }
</script>