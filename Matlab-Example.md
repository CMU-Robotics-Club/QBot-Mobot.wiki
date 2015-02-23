%% Line Tracking

clear all
close all

I = im2double(imread('mobotLine.jpg'));

figure; imshow(I);

%% Edges

gI = rgb2gray(I);

figure; imshow(gI);

edgI = edge(gI, 'canny');

figure; imshow(edgI);

%% Remove mean

pixels = reshape(gI, 1, []);
normI = (gI - mean(pixels)) / std(pixels);

figure; imshow(normI);

%% White pixels

thr = .85;

whiteI = gI < normI;

figure; imshow(whiteI);

%% Slice

y = 210;
range = 1;

slice = gI(y:y+range,:);
figure; imshow(slice);

avg = mean(slice);
figure; plot(avg);
