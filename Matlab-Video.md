%% Line following with horizontal samples

clear all
close all

%% Load
SCALE = .25;

xyloObj = VideoReader('2014-12-11 12.54.43.mov');

nFrames = xyloObj.NumberOfFrames
vidHeight = xyloObj.Height
vidWidth = xyloObj.Width

%% Load frames

try
    load('lineVideo.mat', 'vid');
    disp('Loaded');
catch

    vid = zeros(vidHeight*SCALE,vidWidth*SCALE,nFrames); 
    im = zeros(vidHeight,vidWidth,3,'uint8');
    for k = 1 : nFrames
        im = read(xyloObj,k);
        vid(:,:,k) = imresize(rgb2gray(im2double(im)), SCALE);
    end

    save('lineVideo.mat', 'vid');
    
end

%% Process video

for k = 1 : 1 : nFrames
    im = imrotate(vid(:,:,k),-90);
    imshow(im);
end

