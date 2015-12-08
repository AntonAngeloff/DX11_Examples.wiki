Welcome to the DX11_Examples wiki!

    //Configure swapchain descriptor
    With swapchain_desc do Begin
      BufferCount := 1;
  
      BufferDesc.Width := aWidth;
      BufferDesc.Height := aHeight;
      BufferDesc.Format := DXGI_FORMAT_R8G8B8A8_UNORM;
      BufferDesc.RefreshRate.Numerator := 0;
      BufferDesc.RefreshRate.Denominator := 1;
      BufferDesc.ScanlineOrdering := DXGI_MODE_SCANLINE_ORDER_UNSPECIFIED;
      BufferDesc.Scaling := DXGI_MODE_SCALING_UNSPECIFIED;
  
      BufferUsage := DXGI_USAGE_RENDER_TARGET_OUTPUT;
      OutputWindow := aHWND;
      SampleDesc.Count := 1;
      SampleDesc.Quality := 0;
      Windowed := True;

      SwapEffect := DXGI_SWAP_EFFECT_DISCARD;
      Flags := 0;
    End;