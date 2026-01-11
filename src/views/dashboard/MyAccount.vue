<template>
    <div class="page-my-account">
        <h1 class="title">My account</h1>
        <strong>Organization: </strong> {{ organization.name }}<br>
        <strong>Username: </strong> {{ $store.state.user.username }}

        <hr>

        <div class="buttons">
            <router-link to="/dashboard/my-account/edit-organization" class="button is-light">Edit Organization</router-link>
            <button @click="logout()" class="button is-danger">Log out</button>
        </div>
    </div>
</template>

<script>
import axios from 'axios'

export default {
    name: 'MyAccount',
    async mounted() {
        await this.getOrCreateOrganization()
    },
    data() {
        return {
            organization: {}
        }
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
        logout() {
            axios
                .post("/api/v1/token/logout/")
                .then(response => {
                    axios.defaults.headers.common["Authorization"] = ""

                    localStorage.removeItem("username")
                    localStorage.removeItem("userid")
                    localStorage.removeItem("token")

                    this.$store.commit('removeToken')

                    this.$router.push('/')
                })
                .catch(error => {
                    if (error.response) {
                        console.log(JSON.stringify(error.response.data))
                    } else if (error.message) {
                        console.log(JSON.stringify(error.message))
                    } else {
                        console.log(JSON.stringify(error))
                    }
                })

        }
    }
}
</script>