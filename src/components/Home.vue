<template>
    <div class="container-fluid">
        <div class="row">
            <div class="col col-12 align-items-center justify-content-center">
                <blockquote>
                    &#8220;Welcome {{validUserName}}!&#8221;
                    <footer>
                    <small>
                        <em>&mdash;Financial Services, your Midwest Financial Services Partner.</em>
                    </small>
                    </footer>
                </blockquote>
            </div>
        </div>
    </div>
    <div class="container-fluid">
        <div class="row align-items-center justify-content-center">
            <div class="col col-12 col-sm-10 col-md-10">
                <div class="card-group">
                <div class="card">
                  <img :src="customerImg" class="card-img-top" style="height: 15rem">
                  <div class="card-body">
                    <h5 class="card-title">Customers</h5>
                    <a @click="viewCustomers" class="btn btn-primary">Show Customers</a>
                  </div>
                  <div class="card">
                    <img :src="investmentImg" class="card-img-top" style="height: 15rem">
                    <div class="card-body">
                        <h5 class="card-title">Investments</h5>
                        <a @click="viewInvestments" class="btn btn-primary">Show Investments</a>
                    </div>
                  </div>
                  <div class="card">
                    <img :src="stockImg" class="card-img-top" style="height: 15rem">
                    <div class="card-body">
                        <h5 class="card-title">Stocks</h5>
                        <a @click="viewStocks" class="btn btn-primary">Show Stocks</a>
                    </div>
                  </div>
                </div>
              </div>
            </div>
        </div>
    </div>
</template>
<script>
import router from '../router'
import { APIService } from "../http/APIService";
import customerImg from '@/assets/customer.jpg'
import investmentImg from '@/assets/nonstock.jpg'
import stockImg from '@/assets/stocks.jpg'
import StockList from './StockList.vue';
const apiService = new APIService();
export default {
    name: 'Home',
    beforeCreate() {
    if (localStorage.getItem("isAuthenticated") &&
        JSON.parse(localStorage.getItem("isAuthenticated")) === true ){
          this.authenticated = true
        }
        else {
          this.authenticated = false
        }
   },
    data: () => ({
      validUserName: "Guest",
      authenticated: false,
      customerImg: customerImg,
      investmentImg: investmentImg,
      stockImg: stockImg
    }),
    mounted() {

        if (localStorage.getItem("isAuthenticated")
          && JSON.parse(localStorage.getItem("isAuthenticated")) === true) {
          this.validUserName = JSON.parse(localStorage.getItem("log_user"));
          this.authenticated = true;
          this.getUserInfo();
        }
    },
    methods: {
     getUserInfo() {
       apiService.getUser()
        .then((response) => {
          this.user = response.data;
          localStorage.setItem("is_superuser", JSON.stringify(this.user.is_superuser));
          localStorage.setItem("userID", String(this.user.pk));
          localStorage.setItem("validUserName", this.user.username);
        }).catch(error => {
          if (error.message === "Network Error") { // Verify CORS middleware installed in server settings
            this.showMsg = "axiosError"
          } else {
            this.showMsg = "axiosError";
            router.push("/auth");
          }
        });
     },
      viewCustomers() {
        router.push('/customer-list');
        
      },
      viewInvestments() {
        router.push('/investment-list');
      },
      viewStocks() {
        router.push('/stock-list');
},

      
    }
  }
</script>
<style></style>

