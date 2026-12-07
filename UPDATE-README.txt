ObjektStudio website update — portfolio image restoration

This package restores the three selected-work images using the image files already present in public/images/work.

Updated:
- src/pages/index.astro: GitaOS, UNIGUL and ObjektStudio portfolio cards now reference their matching WebP images.
- Portfolio visuals use a responsive 16:9 image frame with cover cropping and a subtle hover zoom.
- Existing email enquiry form, header, footer, logo and favicon files are preserved from the uploaded project.

Apply:
1. Extract this project folder.
2. Copy/replace its contents into your local ObjektStudio project (or replace only src/pages/index.astro and ensure public/images/work/ contains all three WebP files).
3. Run npm install if dependencies are not installed.
4. Run npm run build, then npm run dev to preview.

Image paths used:
- /images/work/gitaos.webp
- /images/work/unigul.webp
- /images/work/objektstudio.webp
