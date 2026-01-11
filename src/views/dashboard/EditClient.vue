<template>
<div class="page-edit-client">
        <nav class="breadcrumb" aria-label="breadcrumbs">
            <ul>
                <li><router-link to="/dashboard">Dashboard</router-link></li>
                <li><router-link to="/dashboard/clients">Clients</router-link></li>
                <li><router-link :to="{ name: 'Client', params: { id: client.id }}">{{ client.name }}</router-link></li>
                <li class="is-active"><router-link :to="{ name: 'EditClient', params: { id: client.id }}" aria-current="true">Edit</router-link></li>
            </ul>
        </nav>

        <div class="columns is-multiline">
            <div class="column is-12">
                <h1 class="title">Edit - {{ client.name }}</h1>
            </div>

            <div class="column is-6">
                <div class="field">
                    <label>Name</label>

                    <div class="control">
                        <input type="text" name="name" class="input" v-model="client.name">
                    </div>
                </div>

                <div class="field">
                    <label>Email</label>

                    <div class="control">
                        <input type="email" name="email" class="input" v-model="client.email">
                    </div>
                </div>

                <div class="field">
                    <label>Address 1</label>

                    <div class="control">
                        <input type="text" name="address1" class="input" v-model="client.address1">
                    </div>
                </div>

                <div class="field">
                    <label>Address 2</label>

                    <div class="control">
                        <input type="text" name="address2" class="input" v-model="client.address2">
                    </div>
                </div>
            </div>

            <div class="column is-6">
                <div class="field">
                    <label>City</label>

                    <div class="control">
                        <input type="text" name="city" class="input" v-model="client.city">
                    </div>
                </div>

                <div class="field">
                    <label>State</label>

                    <div class="control">
                        <input type="text" name="state" class="input" v-model="client.state">
                    </div>
                </div>

                <div class="field">
                    <label>Zip Code</label>

                    <div class="control">
                        <input type="text" name="zipcode" class="input" v-model="client.zipcode">
                    </div>
                </div>

                <div class="field">
                    <label>Country</label>

                    <div class="control">
                        <input type="text" name="country" class="input" v-model="client.country">
                    </div>
                </div>
            </div>

            <div class="column is-12">
                <div class="field">
                    <div class="buttons">
                        <button class="button is-success" @click="submitForm">Submit</button>
                        <router-link :to="{ name: 'Client', id: client.id }" class="button is-danger">Cancel</router-link>
                    </div>
                </div>
            </div>
        </div>
    </div>
</template>

<script>
import axios from 'axios'
import { toast } from 'bulma-toast'

export default {
    name: 'EditClient',
    data() {
        return {
            client: {}
        }
    },
    mounted() {
        this.getClient()
    },
    methods: {
        getClient() {
            const clientID = this.$route.params.id

            axios
                .get(`/api/v1/clients/${clientID}`)
                .then(response => {
                    toast({
                        message: 'Changes successfully saved',
                        type: 'is-success',
                        //dismissible: true,
                        pauseOnHover: true,
                        duration: 2000,
                        position: 'top-right',
                    })

                    this.client = response.data
                })
                .catch(error => {
                    console.log("Error: ", error)
                })
        },
        submitForm() {
            const clientID = this.$route.params.id

            axios
                .patch(`/api/v1/clients/${clientID}/`, this.client)
                .then(response => {
                    this.$router.push('/dashboard/clients')
                })
                .catch(error => {
                    console.log("Error: ", JSON.stringify(error))
                })
        }
    }
}
</script>