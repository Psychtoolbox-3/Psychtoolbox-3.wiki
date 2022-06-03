I want to overlay a grey image (b) on top of picture (a) and make a round hole in (b) so that only that part of picture (a) is visible.
Could I have any advice on how I can achieve this?
The aim is to make an animation with more and more holes in it (eventually all of (a) will be visible).

'a = imread('test.jpg');
'image_tex = Screen('MakeTexture', main_window, a);
'Screen('DrawTexture', main_window, image_tex);
'Screen('Flip', main_window);

'b = ones(size(a))*128/255; ==> RGB is 128 128 128.
'b = im2uint8(b);
'b = reshape(b,size(a)); ==> No need?
'b = mat2gray(b); ==> Change as object to add alpha.
'[sourceFactorOld, destinationFactorOld] =Screen('BlendFunction',main_window,GL_SRC_ALPHA, GL_ONE_MINUS_SRC_ALPHA);
'image_tex = Screen('MakeTexture', main_window, b);
'Screen('DrawTexture', main_window, image_tex);
'Screen('FillOval', main_window, [255 255 255 255], [30,30,150,50]);
'Screen('Flip', main_window);
