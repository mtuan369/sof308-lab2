<script setup>
import { ref } from 'vue';

// Biến này dùng để xác định Tab nào đang mở (Bài 3)
// 'login' là tab đăng nhập, 'register' là tab đăng ký
const activeTab = ref('login'); 

// Hàm để chuyển đổi Tab
const setActiveTab = (tabName) => {
  activeTab.value = tabName;
};
</script>

<template>
  <div class="container mt-5">
    
    <h3 class="text-danger mb-3 fw-bold">Bài 1: Bảng Thành Phần Dinh Dưỡng</h3>
    
    <div class="card p-3 shadow-sm mb-5" style="max-width: 600px;">
      <h4 class="text-danger text-center mb-3">Bảng Thành Phần Dinh Dưỡng</h4>
      <table class="table table-bordered table-striped">
        <thead class="table-warning">
          <tr>
            <th rowspan="2" class="align-middle text-center">Thành Phần</th>
            <th colspan="2" class="text-center">Giá Trị</th>
          </tr>
          <tr>
            <th class="text-center">Khối Lượng</th>
            <th class="text-center">% DV*</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td>Calories</td>
            <td>200 kcal</td>
            <td>20%</td>
          </tr>
          <tr>
            <td>Chất Béo</td>
            <td>9 g</td>
            <td>14%</td>
          </tr>
          <tr>
            <td>Chất Béo Bão Hòa</td>
            <td>4 g</td>
            <td>20%</td>
          </tr>
          <tr>
            <td>Chất Đạm</td>
            <td>8 g</td>
            <td>16%</td>
          </tr>
          <tr>
            <td>Chất Xơ</td>
            <td>5 g</td>
            <td>20%</td>
          </tr>
          <tr>
            <td>Đường</td>
            <td>12 g</td>
            <td>-</td>
          </tr>
          <tr>
            <td rowspan="2" class="align-middle">Vitamin</td>
            <td>Vitamin C</td>
            <td>25%</td>
          </tr>
          <tr>
            <td>Vitamin D</td>
            <td>10%</td>
          </tr>
        </tbody>
      </table>
    </div>

    <hr class="border border-primary border-3 opacity-50 my-5">

    <h3 class="text-primary mb-3 fw-bold">Bài 4: Kết hợp Tab và Modal</h3>
    
    <div class="p-4 bg-light border rounded shadow-sm" style="max-width: 400px;">
        <h5 class="mb-3">Bài tập ứng dụng Modal cho Tài khoản</h5>
        <button type="button" class="btn btn-primary px-4" data-bs-toggle="modal" data-bs-target="#userModal">
            Tài khoản
        </button>
    </div>

    <div class="modal fade" id="userModal" tabindex="-1" aria-hidden="true">
      <div class="modal-dialog modal-lg"> 
        <div class="modal-content">
          
          <div class="modal-header">
            <h5 class="modal-title fw-bold">ĐĂNG NHẬP / ĐĂNG KÝ</h5>
            <button type="button" class="btn-close" data-bs-dismiss="modal" aria-label="Close"></button>
          </div>

          <div class="modal-body">
            
            <ul class="nav nav-tabs mb-4">
              <li class="nav-item">
                <a class="nav-link" :class="{ active: activeTab === 'register' }" href="#" @click.prevent="setActiveTab('register')">Đăng ký</a>
              </li>
              <li class="nav-item">
                <a class="nav-link" :class="{ active: activeTab === 'login' }" href="#" @click.prevent="setActiveTab('login')">Đăng nhập</a>
              </li>
            </ul>

            <div class="tab-content">
              
              <div v-if="activeTab === 'register'">
                <h4 class="text-center mb-3">Form Đăng Ký Thông Tin</h4>
                <form>
                  <div class="mb-3">
                    <label class="form-label">Họ và Tên</label>
                    <input type="text" class="form-control" placeholder="Nhập họ và tên">
                  </div>
                  <div class="mb-3">
                    <label class="form-label">Email</label>
                    <input type="email" class="form-control" placeholder="Nhập email">
                  </div>
                  <div class="mb-3">
                    <label class="form-label">Số Điện Thoại</label>
                    <input type="text" class="form-control" placeholder="Nhập số điện thoại">
                  </div>
                  <div class="mb-3">
                    <label class="form-label">Mật Khẩu</label>
                    <input type="password" class="form-control" placeholder="Nhập mật khẩu">
                  </div>
                  <div class="mb-3">
                    <label class="form-label">Xác Nhận Mật Khẩu</label>
                    <input type="password" class="form-control" placeholder="Xác nhận mật khẩu">
                  </div>
                  <div class="mb-3">
                    <label class="form-label d-block">Giới Tính:</label>
                    <div class="form-check form-check-inline">
                      <input class="form-check-input" type="radio" name="sex" checked> <label class="form-check-label">Nam</label>
                    </div>
                    <div class="form-check form-check-inline">
                      <input class="form-check-input" type="radio" name="sex"> <label class="form-check-label">Nữ</label>
                    </div>
                  </div>
                  <div class="mb-3">
                    <label class="form-label">Ngôn Ngữ</label>
                    <select class="form-select">
                      <option>Tiếng Việt</option>
                      <option>Tiếng Anh</option>
                    </select>
                  </div>
                  <div class="mb-3 form-check">
                    <input type="checkbox" class="form-check-input">
                    <label class="form-check-label">Tôi đồng ý với các điều khoản</label>
                  </div>
                  <button type="button" class="btn btn-primary w-100">Đăng Ký</button>
                </form>
              </div>

              <div v-if="activeTab === 'login'">
                <h4 class="text-center mb-3">Form Đăng Nhập</h4>
                <form>
                  <div class="mb-3">
                    <label class="form-label">Email</label>
                    <input type="email" class="form-control" placeholder="Nhập email">
                  </div>
                  <div class="mb-3">
                    <label class="form-label">Mật Khẩu</label>
                    <input type="password" class="form-control" placeholder="Nhập mật khẩu">
                  </div>
                  <button type="button" class="btn btn-primary w-100">Đăng Nhập</button>
                </form>
              </div>

            </div>
          </div> 
          </div>
      </div>
    </div>

  </div>
</template>

<style scoped>
/* Màu nền vàng cho tiêu đề bảng */
.table-warning th {
  background-color: #ffc107 !important;
}
</style>