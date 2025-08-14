<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Interactive Image Gallery</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background-color: #f5f5f5;
            color: #333;
            padding: 20px;
        }

        .gallery-header {
            text-align: center;
            margin-bottom: 30px;
            padding-bottom: 15px;
            border-bottom: 2px solid #e0e0e0;
        }

        .gallery-header h1 {
            font-size: 2.5rem;
            margin-bottom: 10px;
            color: #2c3e50;
        }

        .filter-controls {
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            gap: 10px;
            margin-bottom: 30px;
        }

        .filter-btn {
            padding: 8px 16px;
            background-color: #3498db;
            color: white;
            border: none;
            border-radius: 4px;
            cursor: pointer;
            transition: all 0.3s ease;
            font-weight: 500;
        }

        .filter-btn:hover {
            background-color: #2980b9;
            transform: translateY(-2px);
        }

        .filter-btn.active {
            background-color: #2c3e50;
        }

        .gallery-container {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
            gap: 20px;
            padding: 20px 0;
        }

        .gallery-item {
            position: relative;
            overflow: hidden;
            border-radius: 8px;
            box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
            transition: all 0.3s ease;
            aspect-ratio: 1 / 1;
        }

        .gallery-item:hover {
            transform: translateY(-5px);
            box-shadow: 0 8px 16px rgba(0, 0, 0, 0.2);
        }

        .gallery-img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.5s ease;
        }

        .gallery-item:hover .gallery-img {
            transform: scale(1.05);
        }

        .gallery-caption {
            position: absolute;
            bottom: 0;
            left: 0;
            right: 0;
            padding: 15px;
            background: linear-gradient(transparent, rgba(0, 0, 0, 0.7));
            color: white;
            transform: translateY(100%);
            transition: transform 0.3s ease;
        }

        .gallery-item:hover .gallery-caption {
            transform: translateY(0);
        }

        
    </style>
</head>
<body>
    <div class="gallery-header">
        <h1>Premium Gallery</h1>
        <p>Explore our stunning collection of curated images</p>
    </div>

    <div class="filter-controls">
        <button class="filter-btn active" data-filter="all">All</button>
     
    </div>

    <div class="gallery-container">
        <!-- Nature Images -->
        <div class="gallery-item" data-category="">
            <img src="https://storage.googleapis.com/workspace-0f70711f-8b4e-4d94-86f1-2a93ccde5887/image/ee2636a2-41ab-491e-9470-4d4d97aa970a.png" alt="Lush green forest with sunlight filtering through dense canopy" class="gallery-img">
            <div class="gallery-caption">
                <h1>Forest Canopy</h1>
                <p>Sunlight through ancient trees</p>
            </div>
        </div>

        <div class="gallery-item" data-category="">
            <img src="https://storage.googleapis.com/workspace-0f70711f-8b4e-4d94-86f1-2a93ccde5887/image/8b3c7a26-17d4-42ff-a25a-142ffa07299c.png" alt="Majestic mountain range at sunrise with pink and orange sky" class="gallery-img">
            <div class="gallery-caption">
                <h3>Mountain Dawn</h3>
                <p>Sunrise over the peaks</p>
            </div>
        </div>

        <!-- Architecture Images -->
        <div class="gallery-item" data-category=>
            <img src="https://storage.googleapis.com/workspace-0f70711f-8b4e-4d94-86f1-2a93ccde5887/image/ed9493cf-2000-40af-9074-8b31e1ee5069.png" alt="Modern skyscraper with glass facade reflecting blue sky" class="gallery-img">
            <div class="gallery-caption">
                <h3>Urban Reflection</h3>
                <p>Contemporary architecture design</p>
            </div>
        </div>

        <div class="gallery-item" data-category="">
            <img src="https://storage.googleapis.com/workspace-0f70711f-8b4e-4d94-86f1-2a93ccde5887/image/8a8c0c44-1f8d-4949-bb76-81d0c2c00449.png" alt="Historical renaissance building with intricate stone carvings" class="gallery-img">
            <div class="gallery-caption">
                <h3>Historic Landmark</h3>
                <p>Centuries-old architectural marvel</p>
            </div>
        </div>

        

 
 
</body>
</html>

