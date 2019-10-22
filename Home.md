Welcome to the proximity_stitchery wiki!   I have posted my preliminary results here. The algorithm use3d is described below and a computational map is included in the code section.

Algorithm:
Given images A and B find A*∪B*
Get GPS coordinates of images A and B, from image exif data
Represent image A in universal coordinate space A* = MₐA
WLOG Let Ma = I
Represent image B in universal coordinate space B* = MₐMbB
Calculate overlap in universal coordinate space A*∩B*
Crop A and B to overlap region :  A*∩B*   and  (Mb)⁻¹(A*∩B*) respectively
Calculate covariance on each cropped image  Ca and Cb
Ca=  1/N ∑(fk − μ)(fk − μ)T 
Calculate ArgminMb ( L)
L =√ ∑log²(𝜆(Ca,Cb)
Mb[k+1}= Mb[k] + n∇Mb(L)
Ma[0]  = f(GPSw,GPSb) and M[0]= f(GPSa,GPSb)  

