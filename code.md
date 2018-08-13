
```
boundaries = [
	([17, 15, 100], [50, 56, 200]), #red
	([40, 31, 4], [220, 255, 255]), # blue
	([25, 146, 190], [62, 174, 250]), #yellow
	([103, 86, 65], [145, 133, 128])] #gray

#choose color blue    
    colorLower = np.array(boundaries[1][0], dtype = "uint8")
    colorUpper = np.array(boundaries[1][1], dtype = "uint8")
    pts_left = deque(maxlen=128)
    pts_right = deque(maxlen=128)

    # resize the frame, blur it, and convert it to the HSV
    # color space
    img_arrayT_left = imutils.resize(img_arrayT_left, width=320)
    img_arrayT_right = imutils.resize(img_arrayT_right, width=320)
    # blurred = cv2.GaussianBlur(frame, (11, 11), 0)
    hsv_left = cv2.cvtColor(img_arrayT_left, cv2.COLOR_BGR2HSV)
    hsv_right = cv2.cvtColor(img_arrayT_right, cv2.COLOR_BGR2HSV)
    # construct a mask for the color "blue", then perform
    # a series of dilations and erosions to remove any small
    # blobs left in the mask
    mask_left = cv2.inRange(hsv_left, colorLower, colorUpper)
    mask_left = cv2.erode(mask_left, None, iterations=2)
    mask_left = cv2.dilate(mask_left, None, iterations=2)

    mask_right = cv2.inRange(hsv_right, colorLower, colorUpper)
    mask_right = cv2.erode(mask_right, None, iterations=2)
    mask_right = cv2.dilate(mask_right, None, iterations=2)
    # find contours in the mask and initialize the current
    # (x, y) center of the ball
    cnts_left = cv2.findContours(mask_left.copy(), cv2.RETR_EXTERNAL,cv2.CHAIN_APPROX_SIMPLE)[-2]
    center_left = None

    cnts_right = cv2.findContours(mask_right.copy(), cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)[-2]
    center_right = None
    # only proceed if at least one contour was found
    if len(cnts_left) > 0:
        # find the largest contour in the mask, then use
        # it to compute the minimum enclosing circle and
        # centroid
        cl = max(cnts_left, key=cv2.contourArea)
        ((x_left, y_left), radius_left) = cv2.minEnclosingCircle(cl)
        M = cv2.moments(cl)
        center_left = (int(M["m10"] / M["m00"]), int(M["m01"] / M["m00"]))
    else:
        radius_left=0
        x_left=int(320/2)
        y_left=int(240/20)
        # only proceed if the radius meets a minimum size
    if len(cnts_right) > 0:
        # find the largest contour in the mask, then use
        # it to compute the minimum enclosing circle and
        # centroid
        cr = max(cnts_right, key=cv2.contourArea)
        ((x_right, y_right), radius_right) = cv2.minEnclosingCircle(cr)
        M = cv2.moments(cr)
        center_right = (int(M["m10"] / M["m00"]), int(M["m01"] / M["m00"]))
    else:
        radius_right=0
        x_right=int(320/2)
        y_right=int(240/20)
        # only proceed if the radius meets a minimum size

    if radius_left> RADIUSLENGTH:
        # draw the circle and centroid on the frame,
        # then update the list of tracked points
        cv2.circle(img_arrayT_left, (int(x_left), int(y_left)), int(radius_left),(0, 255, 255), 2)
        cv2.circle(img_arrayT_left, center_left, 5, (0, 255, 255), -1)
        #print x,y,radius
    if radius_right> RADIUSLENGTH:
        # draw the circle and centroid on the frame,
        # then update the list of tracked points
        cv2.circle(img_arrayT_right, (int(x_right), int(y_right)), int(radius_right),(0, 255, 255), 2)
        cv2.circle(img_arrayT_right, center_right, 5, (0, 255, 255), -1)
    # update the points queue
    pts_left.append(center_left)
    pts_right.append(center_right)

    # loop over the set of tracked points
    for i in xrange(1, len(pts_left)):
        # if either of the tracked points are None, ignore
        # them
        if pts_left[i - 1] is None or pts_left[i] is None:
            continue
    for i in xrange(1, len(pts_right)):
        # if either of the tracked points are None, ignore
        # them
        if pts_right[i - 1] is None or pts_right[i] is None:
            continue
```