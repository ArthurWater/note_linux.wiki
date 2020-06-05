## ffmpeg
ffmpeg -i out_v1_model.avi -i out_v2_model.avi -filter_complex "[0:v]pad=iw:ih*2[a];[a][1:v]overlay=0:h" out.avi



## mount

mount /dev/hda1 /mnt  
umount /mnt
