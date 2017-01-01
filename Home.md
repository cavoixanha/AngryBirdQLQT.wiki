# Điểm thấp nhất là măt đất: 754
# Điều kiện: x < 1600, y < 754
## vd: 
`<barrier x="955" y="652" type="ice" class="straight-01" rotation="90" ></barrier>  `
###  		y = 652 = 754 - (204/2)
		
**ICE:**
***

STRAIGHT_01: w = 204.0, h = 20.0  
STRAIGHT_02: w = 168.0, h = 20.0  
STRAIGHT_03: w = 83.0, h = 20.0  
STRAIGHT_04: w = 41.0, h = 20.0  
SQUARE_01: w = 41.0, h = 41.0  
SQUARE_02: w = 21.0, h = 20.0  
SQUARE_HOLLOW: w = 82.0, h = 82.0  
TRIANGLE_FILLED: w = 80.0, h = 80.0  
TRIANGLE_HOLLOW: w = 82.0, h = 82.0  
CIRCLE_BIG: w = 73.0, h = 74.0  
CIRCLE_SMALL: w = 46.0, h = 46.0  

**STONE:**
***

STRAIGHT_01: w = 205.0, h = 20.0  
STRAIGHT_02: w = 168.0, h = 20.0  
STRAIGHT_03: w = 83.0, h = 20.0  
STRAIGHT_04: w = 41.0, h = 20.0  
SQUARE_01: w = 83.0, h = 41.0  
SQUARE_02: w = 42.0, h = 41.0  
SQUARE_03: w = 21.0, h = 20.0  
SQUARE_HOLLOW: w = 82.0, h = 82.0  
TRIANGLE_FILLED: w = 80.0, h = 80.0  
TRIANGLE_HOLLOW: w = 82.0, h = 82.0  
CIRCLE_BIG: w = 75.0, h = 73.0  
CIRCLE_SMALL: w = 38.0, h = 37.0  

**WOOD:**
***

**STRAIGHT_01**: w = 205.0, h = 20.0  
w/2 = 102.5  
**STRAIGHT_02**: w = 168.0, h = 21.0      
w/2 = 84  
**STRAIGHT_03**: w = 83.0, h = 20.0       
w/2 = 41.5  
**STRAIGHT_04**: w = 41.0, h = 20.0       
w/2 = 20.5  
**SQUARE_01**: w = 83.0, h = 40.0         
w/2 = 41.5  
**SQUARE_02**: w = 42.0, h = 41.0         
w/2 = 41  
**SQUARE_03**: w = 21.0, h = 20.0         
w/2 = 10.5  
**SQUARE_HOLLOW**: w = 82.0, h = 82.0     
w/2 = 41  
**TRIANGLE_FILLED**: w = 80.0, h = 80.0   
w/2 = 40  
**TRIANGLE_HOLLOW**: w = 82.0, h = 82.0   
w/2 = 41  
**CIRCLE_BIG**: w = 75.0, h = 76.0        
w/2 = 37.5  
**CIRCLE_SMALL**: w = 40.0, h = 41.0      
w/2 = 20  

**PIG:**
***

SMALL: w = 432, h = 48  
## Hướng dẫn sử dụng trên Ubuntu cho nhanh
### Trước Tiên Cài Đặt imView trên Ubuntu
### Bước 1: Vào lấy hình Design
**Nhấn dữ chuột để lấy tọa độ x, tọa độ y sai**
### Bước 3: Tính y và điền vào File xml
![Hình Hướng dẫn lấy tọa độ y](https://uphinhnhanh.com/images/2016/12/21/coordinates49d64.gif)
## Big(Con Heo) thường tâm ở bên trái và ở giữa theo chiều dọc
x = vị trí hiện tại  
y = chiều cao của vật trước - 39(chiều cao hiện tại) (Trên mặt đắt trừ thêm 3 đơn vị)    
## Big(Con Heo) helmet tâm ở bên trái và ở giữa theo chiều dọc
x = vị trí hiện tại  
y = chiều cao của vật trước - 42(chiều cao hiện tại) (Trên mặt đắt trừ thêm 6 đơn vị)  
## Big(Con Heo) small tâm ở bên trái và ở giữa theo chiều dọc
x = vị trí hiện tại  
y = chiều cao của vật trước - 48(chiều cao hiện tại) (Trên mặt đắt trừ thêm 3 đơn vị)  
## Vật cản tâm ở bên trái và ở trên theo chiều dọc
## Gỗ square-01 nằm ngang nên trừ đi 3 đơn vị (không xoay)
## Gỗ square-01 xoay
x = lấy điểm đó trừ đi (chiều cao/2)  
y = chiều cao của vật trước - ( chiều cao hiện tại / 2 )
