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

