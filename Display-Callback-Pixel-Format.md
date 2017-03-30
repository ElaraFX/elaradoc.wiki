### ElaraHomeAPI EH_display_callback回调的像素数据  

在ElaraHomeAPI EH_display_callback回调的rgba像素值float并不会强制clamp到(0, 1)，所以用户在处理Elara回调的像素值之后，在最后显示的时候需要强制clamp到(0, 1)
