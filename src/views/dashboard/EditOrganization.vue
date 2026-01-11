<template>
    <div class="page-edit-organization" :style="{ color:`${organization.secondary_color}`, backgroundColor:`${organization.primary_color}`}">
        <nav class="breadcrumb" aria-label="breadcrumbs">
            <ul>
                <li><router-link to="/dashboard">Dashbaord</router-link></li>
                <li><router-link to="/dashboard/my-account">My Account</router-link></li>
                <li class="is-active"><router-link to="/dashboard/my-account/edit-organization">Edit {{ organization.name }}</router-link></li>

            </ul>
        </nav>

        <div class="columns is-multiline">
            <div class="column is-12">
                <h1 class="title">Edit - {{ organization.name }}</h1>
            </div>

            <div class="column is-12">
                <div class="field">
                    <label>Name</label>
                    <div class="control">
                        <input type="text" class="input" v-model="organization.name"
                    </div>
                </div>

                <div class="field">
                    <label>Organization Number</label>
                    <div class="control">
                        <input type="text" class="input" v-model="organization.org_number">
                    </div>
                </div>

                <div class="field">
                    <label>Bank Account</label>
                    <div class="control">
                        <input type="text" class="input" v-model="organization.bankaccount">
                    </div>
                </div>

                <div class="field">
                    <label>First Invoice</label>
                    <div class="control">
                        <input type="number" class="input" v-model="organization.first_invoice_number">
                    </div>
                </div>

                <div class="field">
                    <label>Email</label>
                    <div class="control">
                        <input type="email" class="input" v-model="organization.email">
                    </div>
                </div>

                <div class="field">
                    <label>Address1</label>
                    <div class="control">
                        <input type="text" class="input" v-model="organization.address1">
                    </div>
                </div>

                <div class="field">
                    <label>Address2</label>
                    <div class="control">
                        <input type="text" class="input" v-model="organization.address2">
                    </div>
                </div>

                <div class="field">
                    <label>City</label>
                    <div class="control">
                        <input type="text" class="input" v-model="organization.city">
                    </div>
                </div>

                 <div class="field">
                    <label>State</label>
                    <div class="control">
                        <input type="text" class="input" v-model="organization.state">
                    </div>
                </div>

                <div class="field">
                    <label>Zipcode</label>
                    <div class="control">
                        <input type="text" class="input" v-model="organization.zipcode">
                    </div>
                </div>

                <div>
                    {{ primaryColor }}
                </div>

                <div class="field">
                    <label>Primary Color</label>
                    <div class="control">
                        <input type="color" class="input" v-model="organization.primary_color">
                    </div>
                </div>

                <div class="field">
                    <label>Secondary Color</label>
                    <div class="control">
                        <input type="color" class="input" v-model="organization.secondary_color">
                    </div>
                </div>

                <div class="field">
                    <label>Alternate Color</label>
                    <div class="control">
                        <input type="color" class="input" v-model="organization.alternate_color">
                    </div>
                </div>
            </div>
            <div class="column is-12">
                <div class="field">
                    <div class="buttons">
                        <button class="button is-success" @click="submitForm">Submit</button>
                        <router-link :to="{ name: 'MyAccount' }" class="button is-danger">Cancel</router-link>
                    </div>
                </div>
            </div>
        </div>
    </div>
</template>

<script>
import axios from 'axios'
import { toast } from 'bulma-toast'

import { ref } from 'vue';

const OrgColor = {}

export default {
    name: 'EditOrganization',
    data() {
        return {
            organization: {},
        }
    },
    async mounted() {
        await this.getOrCreateOrganization();
    },
    methods: {
        getOrCreateOrganization() {
            axios
                .get('/api/v1/organizations/')
                .then(response => {
                    this.organization = response.data[0];
                })
                .catch(error => {
                    console.log("Error: ", JSON.stringify(error))
                })
        },
         submitForm() {
            axios
                .patch(`/api/v1/organizations/${this.organization.id}/`, this.organization)
                .then(response => {
                    toast({
                        message: 'Changes successfully saved',
                        type: 'is-success',
                        //dismissible: true,
                        pauseOnHover: true,
                        duration: 2000,
                        position: 'top-right',
                    })

                    this.$router.push('/dashboard/my-account')
                })
                .catch(error => {
                    console.log("Error: ", JSON.stringify(error))
                })
        }
    }
}
</script>