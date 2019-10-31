Welcome to the proximity_stitchery wiki!   I have posted my preliminary results here. The algorithm used is described below and a computational map is included in the code section.

Algorithm:
1. Given images A and B find A*∪B*
2. Get GPS coordinates of images A and B, from image exif data
3. Represent image A in universal coordinate space A* = MₐA
4. WLOG Let Ma = I
5. Represent image B in universal coordinate space B* = MₐMbB
6. Calculate overlap in universal coordinate space A*∩B*
7. Crop A and B to overlap region :  A*∩B*   and  (Mb)⁻¹(A*∩B*) respectively
8. Calculate covariance on each cropped image  Ca and Cb
9. Ca=  1/N ∑(fk − μ)(fk − μ)T 
10. Calculate ArgminMb ( L)
11. L =√ ∑log²(𝜆(Ca,Cb)
12. Mb[k+1]= Mb[k] + n∇Mb(L)
13. Ma[0]  = f(GPSw,GPSb) and M[0]= f(GPSa,GPSb)  

Proximity Stitcher
# utility functions:
	def get_directory_name(caption):
	def get_file_name(caption):
	def save_file_name(caption)
	def get_exif(i): 
		# gets the file meta data for an image file
	def get_gps_deg(exf): 
		# gets gps data in decimal degrees from image meta data
	def get_r_of_phi(gps): 
		# given a latitude calculates equatorial and polar radius of earth
	def calculate_distance(start_gps_deg,end_gps_deg):
		# calculate the distance between two gps coordinates in feet
	def intersect(line_P,line_Q):
		# find intersection between two lines
	def get_contained_rectangle(corners_A,corners_B):
		# Given the corner points for ImageA and ImageB get containment rectangle
	def get_min_box(pts):
		# Given a set of boundary points calculates min box
	def plot_response_surface(X,Y,Z,X_gd,Y_gd,Z_gd,pf):
		# Plots Response surface and gradient descent points
		# Also saves pickle file

	def plot_solution(ImageA,ImageB,croppedA,croppedB):
		# Plots ImagA, ImageB and croppedA and croppedB
	def cal_covariance(test_image):
		# calculates covariance of an image file
	def calculate_sse(A,B):
		# calculates sum of square error between A and B
	def calculate_eig_loss(A,B):
		# calculates eigen loss between A and B
	def calculate_gradient(fnc,M):
		# calculates gradient of fnc over M
class Proximity_stitcher:
	self.ImageA = None
 	self.ImageB = None
        	self.fn_pickle = ""
        	self.cv2_ImageA = None
       	 self.cv2_ImageB = None
        	self.Ma = np.identity(3,dtype=np.float64)
        	self.Mb = np.identity(3,dtype=np.float64)
        	altitude_bias_left_image = 0.
        	self.exf_A = []
        	self.GPS_A = []
        	altitude_bias_right_image = 0.
        	self.exf_B = []
       	 self.GPS_B = []
        	self.test = []
        	self.pixel_sizeA = 0.0
        	self.h_imageA = 0
        	self.w_imageA = 0
        	self.pixel_sizeB = 0.0
        	self.h_imageB = 0
        	self.w_imageB = 0
       	 self.epochs = 0
        	self.bb_A = []
        	self.bb_B = []
        	self.cov_A = []
        	self.cov_B = []
        	self.A_cropped = None
        	self.B_cropped = None
 self.e_loss_min = 0.
        	self.best_x_from_brute_force = 0.
        	self.best_y_from_brute_force = 0	
	def proximity_stitch(self, imA,imB,fn_pickle):
		# stitches images A and B
		# Calls:
			get_exif(self.ImageA)
			get_gps_deg(self.exf_A)
			calculate_distance(self.GPS_A,self.GPS_B)
			self.find_best_match_brute_force(10)
			self.find_best_match(epochs)
			plot_response_surface(X,Y,Z,X_gd,Y_gd,Z_gd,self.fn_pickle)
		# Returns:
			(self.A_cropped,self.B_cropped)
	def e_loss_from_M(self,Mb):
		# Given Mb calculate e_loss
		Calls:
			self.calculate_overlaps_with_matrix(Mb)
			cal_covariance(self.A_cropped)
			cal_covariance(self.B_cropped)
			calculate_eig_loss(self.cov_A,self.cov_B)
		Returns: 
			e_loss
	def find_best_match(self,epochs):
		# Finds best match by gradient descent
		Calls:
			self.e_loss_from_M(self.Mb)  # self.Mb not passed could be corrupt
			calculate_gradient(self.e_loss_from_M,self.Mb)	
			calculate_gradient(self.e_loss_from_M,self.Mb_last)
	def find_best_match_brute_force(self,tile_size):	
		# Finds best match by by looping over offsets
	calculate_overlaps_with_matrix(self,Mb)
		# Given Mb calculate overlap between ImageA and ImageB
		Calculates:
corners_A
corners_A_star
corners_B
corners_B_star
Calls:
			get_contained_rectangle(corners_A,corners_B_star)
		Calculates:
			self.bb_A
			overlap_AtoB
			Mb_inverse
			min_box_inv
			self.bb_b
			overlap_BtoA
		Returns:
			overlap_AtoB
			overlap_BtoA
def stitch_images():
	# (1) Gets file names
	#(2) Instantiates and calls stitcher
	#(3) calculates sum of squares error
	#(4) Plots solution and saves files	
def main():
	Calls stitch_images
